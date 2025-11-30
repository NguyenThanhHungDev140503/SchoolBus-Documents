# Báo Cáo: Cách Dự Án Sử Dụng Kết Nối Socket

## A. Tổng Quan

Dự án School Bus Management System sử dụng **2 loại socket connection**:

1. **WebSocket Client (ws library)** - Kết nối đến Traccar Server để nhận vị trí GPS realtime
2. **Socket.IO Server** - Cung cấp WebSocket cho frontend để nhận location updates

---

## B. Chi Tiết Triển Khai

### 1. WebSocket Client (TraccarWebSocketService)

**File:** `backend/src/modules/traccar/traccar-websocket.service.ts`

**Mục đích:** Kết nối đến Traccar Server qua WebSocket để nhận vị trí GPS realtime.

#### a) Kết Nối và Xác Thực

- Tạo session cookie qua HTTP API (`/api/session?token=...`)
- Mở WebSocket connection đến `/api/socket` với cookie trong header
- Hỗ trợ tự động reconnect với exponential backoff

```typescript
private async connectWithSession(): Promise<void> {
  // 1. Lấy session cookie từ Traccar API
  const sessionCookie = await this.createSessionCookie(baseUrl, token);
  
  // 2. Mở WebSocket connection với cookie
  this.openWebSocket(baseUrl, sessionCookie);
}
```

#### b) Xử Lý Message

Khi nhận message từ Traccar WebSocket:

1. Parse JSON message chứa `positions[]`
2. Với mỗi position:
   - Tìm Bus tương ứng theo `traccarDeviceId`
   - Lưu vào `LocationEvent` trong database
   - Cập nhật `Bus.currentLat/Lng` và `lastUpdated`
   - Kiểm tra throttle → emit qua Socket.IO gateway cho frontend

```typescript
private async handleWebSocketMessage(data: RawData): Promise<void> {
  const parsed = JSON.parse(text) as TraccarWebSocketMessage;
  const positions = parsed.positions ?? [];
  
  for (const position of positions) {
    // Tìm bus, lưu LocationEvent, cập nhật Bus
    // ...
    
    // Emit realtime update qua Socket.IO gateway
    if (this.locationThrottleService.shouldEmit(bus.id, timestamp)) {
      this.locationEventGateway.emitLocationUpdate(
        bus.id,
        null,
        locationUpdate,
      );
    }
  }
}
```

#### c) Heartbeat và Reconnect

- **Heartbeat:** Ping/pong mỗi 30 giây để kiểm tra kết nối
- **Auto Reconnect:** Tự động kết nối lại khi mất kết nối
- **Exponential Backoff:** Delay tăng dần từ 5s → 60s

```typescript
private startHeartbeat(): void {
  this.heartbeatInterval = setInterval(() => {
    if (now - this.lastHeartbeatAck > HEARTBEAT_TIMEOUT_MS) {
      this.forceReconnect('Heartbeat timeout');
    }
    this.ws.ping();
  }, HEARTBEAT_INTERVAL_MS);
}
```

#### d) Cấu Hình

- **MIN_POSITION_INTERVAL_MS:** 5000ms - Tối thiểu giữa các position được lưu
- **HEARTBEAT_INTERVAL_MS:** 30000ms - Khoảng thời gian ping
- **HEARTBEAT_TIMEOUT_MS:** 45000ms - Timeout cho heartbeat
- **INITIAL_RECONNECT_DELAY_MS:** 5000ms - Delay reconnect ban đầu
- **MAX_RECONNECT_DELAY_MS:** 60000ms - Delay reconnect tối đa

---

### 2. Socket.IO Server (LocationEventGateway)

**File:** `backend/src/modules/location-event/gateways/location-event.gateway.ts`

**Mục đích:** Cung cấp WebSocket cho frontend để nhận location updates realtime.

#### a) Cấu Hình Gateway

```typescript
@WebSocketGateway({
  namespace: '/location-events',
  cors: {
    origin: '*', // TODO: Configure proper CORS for production
    credentials: true,
  },
})
```

**Namespace:** `/location-events` - Frontend kết nối đến namespace này.

#### b) Xác Thực

Client phải gửi JWT token khi kết nối:

- **Query param:** `?token=<jwt_token>`
- **Header:** `Authorization: Bearer <jwt_token>`

Nếu không có token hoặc token không hợp lệ → disconnect ngay lập tức.

```typescript
handleConnection(client: Socket) {
  const token = 
    client.handshake.query.token?.toString() ||
    this.extractTokenFromHeaders(client);
  
  if (!token) {
    client.disconnect();
    return;
  }
  
  // Verify JWT token
  const payload = this.jwtService.verify(token);
  (client as AuthenticatedSocket).user = payload;
}
```

#### c) Subscribe/Unsubscribe

**Event: `subscribe`**

Client đăng ký nhận updates cho một bus hoặc trip:

```typescript
// Payload
{
  busId?: number,    // Hoặc
  tripId?: number    // (mutually exclusive)
}

// Response
{
  success: true,
  room: "bus:123" | "trip:456",
  message: "Subscribed to bus 123"
}
```

Client sẽ join room `bus:{id}` hoặc `trip:{id}`.

**Event: `unsubscribe`**

Client hủy đăng ký:

```typescript
// Payload
{
  busId?: number,
  tripId?: number
}
```

Client sẽ leave room tương ứng.

#### d) Emit Location Updates

Server phát location update đến các clients đã subscribe:

**Event: `location:update`** (server → client)

```typescript
// Payload: LocationUpdateDto
{
  busId: number,
  tripId: number | null,
  latitude: number,
  longitude: number,
  speedKph: number | null,
  heading: number | null,
  timestamp: string  // ISO 8601
}
```

```typescript
emitLocationUpdate(busId: number, tripId: number | null, locationData: LocationUpdateDto): void {
  // Emit to bus room
  const busRoom = `bus:${busId}`;
  this.server.to(busRoom).emit('location:update', locationData);
  
  // Emit to trip room if tripId provided
  if (tripId !== null) {
    const tripRoom = `trip:${tripId}`;
    this.server.to(tripRoom).emit('location:update', locationData);
  }
}
```

---

### 3. LocationThrottleService

**File:** `backend/src/modules/location-event/location-throttle.service.ts`

**Mục đích:** Giới hạn tần suất emit để tránh quá tải client với quá nhiều updates.

#### Cơ Chế

- Mỗi bus chỉ emit tối đa **1 lần** mỗi khoảng thời gian (mặc định: 2000ms)
- Lưu `lastEmitAt` trong memory (Map<busId, timestamp>)
- Kiểm tra: nếu đã quá `minIntervalMs` kể từ lần emit trước → cho phép emit
- Nếu chưa đủ thời gian → throttle (chặn emit)

```typescript
shouldEmit(busId: number, timestamp: Date): boolean {
  const now = timestamp.getTime();
  const lastEmitAt = this.lastEmitTimestamps.get(busId);
  
  if (lastEmitAt === undefined) {
    // First emission for this bus
    this.lastEmitTimestamps.set(busId, now);
    return true;
  }
  
  const timeSinceLastEmit = now - lastEmitAt;
  
  if (timeSinceLastEmit >= this.minIntervalMs) {
    // Enough time has passed
    this.lastEmitTimestamps.set(busId, now);
    return true;
  }
  
  // Throttled
  return false;
}
```

#### Cấu Hình

- **Environment variable:** `LOCATION_EMIT_MIN_INTERVAL_MS` (default: 2000ms)

---

## C. Luồng Dữ Liệu Tổng Thể

```mermaid
sequenceDiagram
    participant GPS as GPS Device
    participant Traccar as Traccar Server
    participant WS as TraccarWebSocketService<br/>(WebSocket Client)
    participant DB as PostgreSQL
    participant Throttle as LocationThrottleService
    participant Gateway as LocationEventGateway<br/>(Socket.IO Server)
    participant Client as Frontend Client<br/>(Socket.IO Client)

    GPS->>Traccar: Gửi vị trí (TCP/UDP)
    Traccar->>WS: WebSocket message (positions[])
    
    loop Mỗi Position
        WS->>DB: Tìm Bus theo traccarDeviceId
        alt Bus tồn tại
            WS->>DB: Tạo LocationEvent
            WS->>DB: Cập nhật Bus.currentLat/Lng
            WS->>Throttle: shouldEmit(busId, timestamp)?
            alt Được phép emit (≥ 2s từ lần trước)
                WS->>Gateway: emitLocationUpdate(busId, tripId, LocationUpdateDto)
                Gateway->>Client: Emit 'location:update' tới room bus:{id}
            else Bị throttle (< 2s)
                WS->>WS: Log debug, bỏ qua emit
            end
        else Bus không tồn tại
            WS->>WS: Log warning, bỏ qua
        end
    end
```

### Luồng Chi Tiết

1. **GPS Device** → Gửi vị trí đến **Traccar Server** (TCP/UDP)
2. **Traccar Server** → Gửi positions qua WebSocket đến **TraccarWebSocketService**
3. **TraccarWebSocketService**:
   - Parse message, tìm Bus tương ứng
   - Lưu vào `LocationEvent` table
   - Cập nhật `Bus.currentLat/Lng`
   - Kiểm tra throttle
   - Nếu được phép → gọi `LocationEventGateway.emitLocationUpdate()`
4. **LocationEventGateway**:
   - Phát `location:update` event đến room `bus:{id}` hoặc `trip:{id}`
5. **Frontend Clients** (đã subscribe) → Nhận location update realtime

---

## D. Dependencies

### Backend (`package.json`)

```json
{
  "dependencies": {
    "ws": "^8.18.0",                              // WebSocket client cho Traccar
    "socket.io": "^4.8.1",                        // Socket.IO server
    "@nestjs/websockets": "^11.1.9",              // NestJS WebSocket module
    "@nestjs/platform-socket.io": "^11.1.9"      // Socket.IO adapter cho NestJS
  },
  "devDependencies": {
    "socket.io-client": "^4.8.1",                 // Socket.IO client (cho testing)
    "@types/ws": "^8.18.1"                       // TypeScript types cho ws
  }
}
```

---

## E. Cấu Hình Environment Variables

### Traccar WebSocket

- `TRACCAR_WS_ENABLED`: Bật/tắt WebSocket integration (default: `true`)
- `TRACCAR_BASE_URL`: URL Traccar server (default: `https://demo.traccar.org`)
- `TRACCAR_TOKEN`: Token xác thực Traccar (required)

### Location Throttle

- `LOCATION_EMIT_MIN_INTERVAL_MS`: Khoảng thời gian tối thiểu giữa các emit (default: `2000ms`)

### Socket.IO Authentication

- `JWT_SECRET`: Secret key cho JWT authentication (required)

---

## F. Module Structure

### TraccarModule

```typescript
@Module({
  imports: [HttpModule, PrismaModule, LocationEventModule],
  controllers: [TraccarController],
  providers: [
    TraccarService,
    TraccarSyncService,
    TraccarWebSocketService  // WebSocket client service
  ],
  exports: [TraccarService],
})
export class TraccarModule {}
```

### LocationEventModule

```typescript
@Module({
  controllers: [LocationEventController],
  providers: [
    LocationEventService,
    LocationEventRepository,
    LocationEventGateway,        // Socket.IO gateway
    LocationThrottleService,      // Throttle service
  ],
  exports: [
    LocationEventService,
    LocationEventGateway,        // Export để TraccarModule sử dụng
    LocationThrottleService,
  ],
})
export class LocationEventModule {}
```

---

## G. Frontend Integration (Hướng Dẫn)

### Kết Nối Socket.IO

```javascript
import io from 'socket.io-client';

// Kết nối đến namespace /location-events
const socket = io('http://localhost:3000/location-events', {
  query: {
    token: 'your_jwt_token'  // Hoặc dùng Authorization header
  },
  // Hoặc
  extraHeaders: {
    Authorization: 'Bearer your_jwt_token'
  }
});

socket.on('connect', () => {
  console.log('Connected to location-events namespace');
});

socket.on('disconnect', () => {
  console.log('Disconnected');
});
```

### Subscribe to Location Updates

```javascript
// Subscribe to bus location updates
socket.emit('subscribe', { busId: 123 }, (response) => {
  if (response.success) {
    console.log(`Subscribed to ${response.room}`);
  } else {
    console.error('Subscribe error:', response.error);
  }
});

// Subscribe to trip location updates
socket.emit('subscribe', { tripId: 456 }, (response) => {
  console.log(`Subscribed to ${response.room}`);
});
```

### Nhận Location Updates

```javascript
socket.on('location:update', (data) => {
  console.log('Location update:', {
    busId: data.busId,
    tripId: data.tripId,
    latitude: data.latitude,
    longitude: data.longitude,
    speedKph: data.speedKph,
    heading: data.heading,
    timestamp: data.timestamp
  });
  
  // Update map marker, etc.
});
```

### Unsubscribe

```javascript
socket.emit('unsubscribe', { busId: 123 }, (response) => {
  console.log(`Unsubscribed from ${response.room}`);
});
```

---

## H. Đặc Điểm Kỹ Thuật

### 1. Throttling

- **Mục đích:** Tránh quá tải client với quá nhiều updates
- **Cơ chế:** Mỗi bus chỉ emit tối đa 1 lần mỗi `LOCATION_EMIT_MIN_INTERVAL_MS` (default: 2s)
- **Lợi ích:**
  - Giảm số lượng event gửi tới client
  - Tránh nghẽn mạng
  - Logic tập trung, dễ test và tái sử dụng

### 2. Room-Based Subscription

- **Bus Room:** `bus:{id}` - Tất cả clients subscribe bus này sẽ nhận updates
- **Trip Room:** `trip:{id}` - Tất cả clients subscribe trip này sẽ nhận updates
- **Lợi ích:**
  - Broadcast hiệu quả
  - Dễ quản lý subscriptions
  - Hỗ trợ nhiều clients cùng lúc

### 3. Authentication

- **JWT-based:** Client phải gửi JWT token khi kết nối
- **Validation:** Token được verify ngay khi connect
- **User Context:** User info được attach vào socket để sử dụng sau này

### 4. Error Handling

- **WebSocket Client:**
  - Tự động reconnect khi mất kết nối
  - Exponential backoff để tránh spam reconnect
  - Heartbeat để phát hiện dead connection
  
- **Socket.IO Gateway:**
  - Log errors nhưng không throw để tránh crash
  - Disconnect clients với invalid token
  - Graceful handling khi emit fails

### 5. Database Integration

- **LocationEvent:** Lưu tất cả positions vào database
- **Bus Update:** Cập nhật `currentLat/Lng` và `lastUpdated` cho quick access
- **Source Tracking:** Đánh dấu source là `gateway` (từ Traccar WebSocket)

---

## I. Testing

### Unit Tests

- `backend/test/unit/traccar/traccar-websocket.service.spec.ts` - Test TraccarWebSocketService
- `backend/test/unit/location-event/` - Test LocationEventGateway và LocationThrottleService

### Manual Testing

1. **Test WebSocket Connection:**
   - Kiểm tra log khi TraccarWebSocketService kết nối
   - Verify positions được lưu vào database
   - Verify location updates được emit qua Socket.IO

2. **Test Socket.IO Gateway:**
   - Kết nối với JWT token
   - Subscribe to bus/trip
   - Verify nhận `location:update` events
   - Test unsubscribe

---

## J. Kết Luận

Dự án sử dụng **2 loại socket connection**:

1. **WebSocket Client (ws library)** - Nhận vị trí realtime từ Traccar Server
2. **Socket.IO Server** - Phát location updates cho frontend clients

### Đặc Điểm Nổi Bật

- ✅ **JWT Authentication** cho Socket.IO clients
- ✅ **Throttling** để tránh quá tải
- ✅ **Auto Reconnect** với exponential backoff
- ✅ **Heartbeat** để phát hiện dead connection
- ✅ **Room-based Subscription** (theo bus hoặc trip)
- ✅ **Database Integration** - Lưu tất cả positions
- ✅ **Error Handling** robust

### Luồng Hoạt Động

```
GPS Device → Traccar Server → TraccarWebSocketService → 
  ├─→ LocationEvent (Database)
  ├─→ Bus.currentLat/Lng (Database)
  └─→ LocationThrottleService → LocationEventGateway → Frontend Clients
```

Frontend có thể kết nối đến namespace `/location-events`, subscribe theo `busId` hoặc `tripId`, và nhận event `location:update` realtime để hiển thị trên bản đồ.

---

**Tài liệu được tạo:** `backend/docs/socket-implementation.md`  
**Ngày cập nhật:** 2025-01-27



