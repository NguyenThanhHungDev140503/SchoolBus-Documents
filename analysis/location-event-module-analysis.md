# Phân Tích Module Location Event

## Tổng Quan

Module `location-event` là module quản lý và phát tán real-time location updates từ các nguồn khác nhau (GPS devices, Traccar, etc.). Module này cung cấp:
- CRUD operations cho LocationEvent
- WebSocket gateway để phát tán real-time location updates
- Throttling service để kiểm soát tần suất phát tán
- REST API endpoints để quản lý location events

---

## Cấu Trúc Module

### 1. **LocationEventModule** (`location-event.module.ts`)

**Chức năng:**
- Đăng ký module với NestJS
- Export các services và gateway để các module khác có thể sử dụng

**Exports:**
```typescript
exports: [
  LocationEventService,      // Service chính cho CRUD operations
  LocationEventGateway,      // WebSocket gateway cho real-time updates
  LocationThrottleService,  // Service để throttle emissions
]
```

**Providers:**
- `LocationEventService` - Service chính cho CRUD operations
- `LocationEventRepository` - Repository layer (không export)
- `LocationEventGateway` - WebSocket gateway
- `LocationThrottleService` - Throttling service

**Controllers:**
- `LocationEventController` - REST API endpoints

---

## 2. **LocationEventService** (`location-event.service.ts`)

### Chức Năng Chính

Service này cung cấp các method để quản lý LocationEvent trong database.

### Public Methods (Có thể sử dụng từ module khác)

#### 2.1. `create(createLocationEventDto): Promise<LocationEventResponseDto>`
- **Mô tả:** Tạo LocationEvent mới
- **Parameters:**
  - `createLocationEventDto: CreateLocationEventDto`
    - `busId: number` - ID của bus (bắt buộc)
    - `tripId?: number` - ID của trip (optional)
    - `timestamp: Date` - Thời gian
    - `latitude: number` - Vĩ độ
    - `longitude: number` - Kinh độ
    - `speedKph?: number` - Tốc độ (km/h)
    - `heading?: number` - Hướng (degrees)
    - `source: LocationSource` - Nguồn (device, gateway, etc.)
- **Trả về:** `LocationEventResponseDto`

#### 2.2. `findAll(query): Promise<LocationEventResponseDto[]>`
- **Mô tả:** Lấy danh sách LocationEvent với filters (không phân trang)
- **Parameters:**
  - `query: QueryLocationEventDto`
    - `tripId?: number`
    - `busId?: number`
    - `source?: LocationSource`
    - `timestampFrom?: string` (ISO 8601)
    - `timestampTo?: string` (ISO 8601)
    - `speedMin?: number`
    - `speedMax?: number`
- **Trả về:** Mảng `LocationEventResponseDto[]`

#### 2.3. `findAllWithPagination(query): Promise<PageableLocationEventResponseDto>`
- **Mô tả:** Lấy danh sách LocationEvent với phân trang
- **Parameters:**
  - `query: PaginatedQueryLocationEventDto` (extends QueryLocationEventDto)
    - `page: number` - Trang hiện tại
    - `limit: number` - Số lượng mỗi trang
    - `sortBy?: string` - Trường để sort
    - `sortOrder?: 'asc' | 'desc'` - Thứ tự sort
    - Plus tất cả filters từ `QueryLocationEventDto`
- **Trả về:** `PageableLocationEventResponseDto` với `data`, `meta` (total, page, limit, totalPages)

#### 2.4. `findOne(id): Promise<LocationEventResponseDto>`
- **Mô tả:** Lấy LocationEvent theo ID
- **Parameters:**
  - `id: number` - ID của LocationEvent
- **Trả về:** `LocationEventResponseDto`
- **Throws:** `NotFoundException` nếu không tìm thấy

#### 2.5. `update(id, updateLocationEventDto): Promise<LocationEventResponseDto>`
- **Mô tả:** Cập nhật LocationEvent
- **Parameters:**
  - `id: number` - ID của LocationEvent
  - `updateLocationEventDto: UpdateLocationEventDto` - Tương tự CreateLocationEventDto nhưng tất cả fields đều optional
- **Trả về:** `LocationEventResponseDto`
- **Throws:** `NotFoundException` nếu không tìm thấy

#### 2.6. `remove(id): Promise<void>`
- **Mô tả:** Xóa LocationEvent
- **Parameters:**
  - `id: number` - ID của LocationEvent
- **Throws:** `NotFoundException` nếu không tìm thấy

### Filter Logic

Service tự động build Prisma filter từ query parameters:
- `tripId` → `filter.tripId = query.tripId`
- `busId` → `filter.busId = query.busId`
- `source` → `filter.source = query.source`
- `timestampFrom/timestampTo` → `filter.timestamp.gte/lte`
- `speedMin/speedMax` → `filter.speedKph.gte/lte`

---

## 3. **LocationEventController** (`location-event.controller.ts`)

### REST API Endpoints

Tất cả endpoints yêu cầu quyền **ADMIN** (`@Roles(UserRoleEnum.admin)`).

#### 3.1. `POST /location-event`
- **Mô tả:** Tạo LocationEvent mới
- **Body:** `CreateLocationEventDto`
- **Response:** `LocationEventResponseDto`
- **Swagger:** Có documentation

#### 3.2. `GET /location-event`
- **Mô tả:** Lấy danh sách LocationEvent (không phân trang)
- **Query Parameters:** `QueryLocationEventDto`
- **Response:** `LocationEventResponseDto[]`
- **Swagger:** Có documentation

#### 3.3. `GET /location-event/paginated`
- **Mô tả:** Lấy danh sách LocationEvent (có phân trang)
- **Query Parameters:** `PaginatedQueryLocationEventDto`
- **Response:** `PageableLocationEventResponseDto`
- **Swagger:** Có documentation

#### 3.4. `GET /location-event/:id`
- **Mô tả:** Lấy LocationEvent theo ID
- **Response:** `LocationEventResponseDto`
- **Swagger:** Có documentation

#### 3.5. `PATCH /location-event/:id`
- **Mô tả:** Cập nhật LocationEvent
- **Body:** `UpdateLocationEventDto`
- **Response:** `LocationEventResponseDto`
- **Swagger:** Có documentation

#### 3.6. `DELETE /location-event/:id`
- **Mô tả:** Xóa LocationEvent
- **Response:** `void`
- **Swagger:** Có documentation

---

## 4. **LocationEventGateway** (`gateways/location-event.gateway.ts`)

### Chức Năng

WebSocket Gateway để phát tán real-time location updates đến clients đã subscribe.

### WebSocket Namespace

- **Namespace:** `/location-events`
- **CORS:** Cho phép tất cả origins (cần config cho production)

### Authentication

- **Method:** JWT token
- **Source:** 
  - Query parameter: `?token=JWT_TOKEN`
  - Authorization header: `Bearer JWT_TOKEN`
- **Validation:** Verify token với `JWT_SECRET`
- **Unauthenticated:** Tự động disconnect

### WebSocket Events

#### 4.1. Client → Server: `subscribe`
- **Mô tả:** Subscribe để nhận location updates cho bus hoặc trip
- **Body:** `SubscribeLocationDto`
  - `busId?: number` - Subscribe theo bus
  - `tripId?: number` - Subscribe theo trip
  - **Lưu ý:** Phải có một trong hai, không được có cả hai
- **Response:**
  ```typescript
  {
    success: true,
    room: "bus:1" | "trip:1",
    message: "Subscribed to bus 1" | "Subscribed to trip 1"
  }
  ```
- **Rooms:** 
  - Bus: `bus:{busId}`
  - Trip: `trip:{tripId}`

#### 4.2. Client → Server: `unsubscribe`
- **Mô tả:** Unsubscribe khỏi location updates
- **Body:** `UnsubscribeLocationDto`
  - `busId?: number`
  - `tripId?: number`
- **Response:** Tương tự subscribe

#### 4.3. Server → Client: `location:update`
- **Mô tả:** Location update được emit đến clients đã subscribe
- **Payload:** `LocationUpdateDto`
  ```typescript
  {
    busId: number,
    tripId: number | null,
    latitude: number,
    longitude: number,
    speedKph: number | null,
    heading: number | null,
    timestamp: string (ISO 8601)
  }
  ```

### Public Methods (Có thể sử dụng từ module khác)

#### 4.4. `emitLocationUpdate(busId, tripId, locationData): void`
- **Mô tả:** Emit location update đến các clients đã subscribe
- **Parameters:**
  - `busId: number` - ID của bus
  - `tripId: number | null` - ID của trip (có thể null)
  - `locationData: LocationUpdateDto` - Dữ liệu location
- **Logic:**
  1. Emit đến room `bus:{busId}` nếu có clients
  2. Emit đến room `trip:{tripId}` nếu `tripId` không null và có clients
- **Error Handling:** Log error nhưng không throw (để tránh crash caller service)

### Lifecycle Hooks

- **handleConnection(client):** Xác thực JWT và attach user info vào socket
- **handleDisconnect(client):** Log khi client disconnect

---

## 5. **LocationThrottleService** (`location-throttle.service.ts`)

### Chức Năng

Service để throttle location update emissions, đảm bảo mỗi bus chỉ emit tối đa một update mỗi khoảng thời gian nhất định.

### Configuration

- **Environment Variable:** `LOCATION_EMIT_MIN_INTERVAL_MS`
- **Default:** 2000ms (2 giây)
- **Validation:** Nếu giá trị <= 0 hoặc invalid, sử dụng default 2000ms

### Public Methods (Có thể sử dụng từ module khác)

#### 5.1. `shouldEmit(busId, timestamp): boolean`
- **Mô tả:** Kiểm tra xem có nên emit location update cho bus này không
- **Parameters:**
  - `busId: number` - ID của bus
  - `timestamp: Date` - Timestamp của location update
- **Logic:**
  - Lần đầu tiên cho bus → `true`
  - Nếu đã đủ thời gian (>= minIntervalMs) → `true` và update timestamp
  - Nếu chưa đủ thời gian → `false` và tăng throttle count
- **Trả về:** `true` nếu nên emit, `false` nếu bị throttle

#### 5.2. `getThrottleCount(): number`
- **Mô tả:** Lấy số lượng updates đã bị throttle (cho monitoring/debugging)
- **Trả về:** Số lượng throttle count

#### 5.3. `clearBus(busId): void`
- **Mô tả:** Xóa throttle state cho một bus cụ thể (useful cho testing/cleanup)
- **Parameters:**
  - `busId: number` - ID của bus

#### 5.4. `clearAll(): void`
- **Mô tả:** Xóa tất cả throttle state (useful cho testing/cleanup)

### Throttling Logic

- Sử dụng in-memory Map để lưu `lastEmitTimestamps` cho mỗi bus
- Mỗi bus được throttle độc lập
- Log debug mỗi 100 lần throttle để tránh spam logs

---

## 6. **LocationEventRepository** (`location-event.repository.ts`)

### Chức Năng

Repository layer kế thừa từ `BaseRepository`, cung cấp các method CRUD cơ bản.

### Methods (Internal, không export)

- `create()` - Tạo LocationEvent
- `findById()` - Tìm theo ID
- `findByFilter()` - Tìm với filter
- `findByFilterWithPagination()` - Tìm với filter và phân trang
- `update()` - Cập nhật
- `delete()` - Xóa

---

## Cách Module Khác Sử Dụng LocationEventModule

### Import Module

```typescript
import { LocationEventModule } from './modules/location-event/location-event.module';

@Module({
  imports: [LocationEventModule],
  // ...
})
export class YourModule {}
```

### 1. Sử dụng LocationEventService

```typescript
import { LocationEventService } from './modules/location-event/location-event.service';

@Injectable()
export class YourService {
  constructor(private readonly locationEventService: LocationEventService) {}

  async someMethod() {
    // Tạo LocationEvent
    const event = await this.locationEventService.create({
      busId: 1,
      tripId: 2,
      timestamp: new Date(),
      latitude: 10.123,
      longitude: 106.654,
      speedKph: 50,
      heading: 90,
      source: LocationSource.device,
    });

    // Lấy danh sách với filter
    const events = await this.locationEventService.findAll({
      busId: 1,
      timestampFrom: '2024-01-01T00:00:00Z',
      timestampTo: '2024-01-01T23:59:59Z',
    });

    // Lấy với phân trang
    const paginated = await this.locationEventService.findAllWithPagination({
      busId: 1,
      page: 1,
      limit: 10,
      sortBy: 'timestamp',
      sortOrder: 'desc',
    });
  }
}
```

### 2. Sử dụng LocationEventGateway

```typescript
import { LocationEventGateway } from './modules/location-event/gateways/location-event.gateway';
import { LocationUpdateDto } from './modules/location-event/dto/location-update.dto';

@Injectable()
export class YourService {
  constructor(
    private readonly locationEventGateway: LocationEventGateway,
  ) {}

  async someMethod() {
    // Emit location update đến subscribed clients
    const locationUpdate: LocationUpdateDto = {
      busId: 1,
      tripId: 2,
      latitude: 10.123,
      longitude: 106.654,
      speedKph: 50,
      heading: 90,
      timestamp: new Date().toISOString(),
    };

    this.locationEventGateway.emitLocationUpdate(
      1, // busId
      2, // tripId
      locationUpdate,
    );
  }
}
```

### 3. Sử dụng LocationThrottleService

```typescript
import { LocationThrottleService } from './modules/location-event/location-throttle.service';

@Injectable()
export class YourService {
  constructor(
    private readonly locationThrottleService: LocationThrottleService,
  ) {}

  async someMethod() {
    const timestamp = new Date();

    // Kiểm tra xem có nên emit không
    if (this.locationThrottleService.shouldEmit(busId, timestamp)) {
      // Emit location update
      this.locationEventGateway.emitLocationUpdate(...);
    }

    // Lấy throttle count để monitoring
    const throttleCount = this.locationThrottleService.getThrottleCount();
  }
}
```

### Ví Dụ Thực Tế: TraccarWebSocketService

Module `traccar` sử dụng LocationEventModule như sau:

```typescript
// 1. Import LocationEventModule trong traccar.module.ts
imports: [LocationEventModule]

// 2. Inject LocationEventGateway và LocationThrottleService
constructor(
  private readonly locationEventGateway: LocationEventGateway,
  private readonly locationThrottleService: LocationThrottleService,
) {}

// 3. Sử dụng khi nhận position từ WebSocket
if (this.locationThrottleService.shouldEmit(bus.id, timestamp)) {
  const locationUpdate: LocationUpdateDto = {
    busId: bus.id,
    tripId: null,
    latitude: position.latitude,
    longitude: position.longitude,
    speedKph: speedKph ?? null,
    heading: position.course ?? null,
    timestamp: timestamp.toISOString(),
  };

  this.locationEventGateway.emitLocationUpdate(
    bus.id,
    null,
    locationUpdate,
  );
}
```

---

## Dependencies

### Internal Dependencies

- `PrismaService` - Database operations
- `JwtService` - JWT authentication cho WebSocket
- `ConfigService` - Configuration

### External Dependencies

- `@nestjs/websockets` - WebSocket support
- `socket.io` - WebSocket library
- `@prisma/client` - Prisma ORM

---

## Data Flow

### 1. Location Event Creation Flow

```
External Service (e.g., TraccarWebSocketService)
  ↓
LocationEventService.create()
  ↓
LocationEventRepository.create()
  ↓
Prisma Database
  ↓
LocationEventResponseDto
```

### 2. Real-time Update Flow

```
External Service (e.g., TraccarWebSocketService)
  ↓
LocationThrottleService.shouldEmit() (check throttle)
  ↓
LocationEventGateway.emitLocationUpdate()
  ↓
Socket.IO Rooms (bus:{busId} or trip:{tripId})
  ↓
Subscribed Clients receive 'location:update' event
```

### 3. Client Subscription Flow

```
Client WebSocket Connection
  ↓
JWT Authentication (handleConnection)
  ↓
Client sends 'subscribe' event
  ↓
LocationEventGateway.handleSubscribe()
  ↓
Client joins room (bus:{busId} or trip:{tripId})
  ↓
Client receives 'location:update' events
```

### 4. REST API Flow

```
Client HTTP Request
  ↓
LocationEventController
  ↓
LocationEventService
  ↓
LocationEventRepository
  ↓
Prisma Database
  ↓
Response DTO
```

---

## WebSocket Client Usage

### Connection

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000/location-events', {
  query: {
    token: 'YOUR_JWT_TOKEN'
  },
  // Hoặc
  extraHeaders: {
    Authorization: 'Bearer YOUR_JWT_TOKEN'
  }
});
```

### Subscribe to Bus Updates

```javascript
socket.emit('subscribe', { busId: 1 });

socket.on('location:update', (data) => {
  console.log('Location update:', data);
  // {
  //   busId: 1,
  //   tripId: null,
  //   latitude: 10.123,
  //   longitude: 106.654,
  //   speedKph: 50,
  //   heading: 90,
  //   timestamp: '2024-01-01T00:00:00Z'
  // }
});
```

### Subscribe to Trip Updates

```javascript
socket.emit('subscribe', { tripId: 2 });
socket.on('location:update', (data) => { ... });
```

### Unsubscribe

```javascript
socket.emit('unsubscribe', { busId: 1 });
// hoặc
socket.emit('unsubscribe', { tripId: 2 });
```

---

## Tổng Kết

### Module Cung Cấp

1. **LocationEventService** (exported):
   - `create()` - Tạo LocationEvent
   - `findAll()` - Lấy danh sách (không phân trang)
   - `findAllWithPagination()` - Lấy danh sách (có phân trang)
   - `findOne()` - Lấy theo ID
   - `update()` - Cập nhật
   - `remove()` - Xóa

2. **LocationEventGateway** (exported):
   - `emitLocationUpdate()` - Emit location update đến subscribed clients
   - WebSocket events: `subscribe`, `unsubscribe`, `location:update`

3. **LocationThrottleService** (exported):
   - `shouldEmit()` - Kiểm tra có nên emit không
   - `getThrottleCount()` - Lấy số lượng throttle
   - `clearBus()` - Xóa throttle state cho bus
   - `clearAll()` - Xóa tất cả throttle state

4. **REST API Endpoints** (admin only):
   - `POST /location-event` - Tạo
   - `GET /location-event` - Lấy danh sách
   - `GET /location-event/paginated` - Lấy danh sách (phân trang)
   - `GET /location-event/:id` - Lấy theo ID
   - `PATCH /location-event/:id` - Cập nhật
   - `DELETE /location-event/:id` - Xóa

### Module Thực Hiện

1. **Quản lý LocationEvent** - CRUD operations
2. **Real-time Updates** - WebSocket gateway để phát tán location updates
3. **Throttling** - Kiểm soát tần suất phát tán để tránh spam clients
4. **Authentication** - JWT authentication cho WebSocket connections
5. **Room Management** - Quản lý subscriptions theo bus hoặc trip

### Module Khác Có Thể

- Import `LocationEventModule` vào module của mình
- Inject `LocationEventService` để quản lý LocationEvent
- Inject `LocationEventGateway` để emit real-time updates
- Inject `LocationThrottleService` để kiểm soát tần suất emit
- Sử dụng REST API endpoints (nếu có quyền admin)
- Kết nối WebSocket và subscribe để nhận real-time updates

