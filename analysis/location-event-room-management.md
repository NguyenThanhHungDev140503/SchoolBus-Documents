# Phân Tích Chi Tiết Room Management trong Location Event Module

## Tổng Quan

Room Management là cơ chế quản lý subscriptions của clients vào các location updates cụ thể. Module sử dụng **Socket.IO Rooms** để nhóm các clients theo bus hoặc trip, cho phép phát tán location updates hiệu quả đến đúng đối tượng.

---

## Kiến Trúc Room Management

### 1. Room Naming Convention

Module sử dụng 2 loại room với naming pattern nhất quán:

#### 1.1. Bus Rooms
- **Pattern:** `bus:{busId}`
- **Ví dụ:** `bus:1`, `bus:2`, `bus:100`
- **Mục đích:** Nhóm tất cả clients đang theo dõi location của một bus cụ thể

#### 1.2. Trip Rooms
- **Pattern:** `trip:{tripId}`
- **Ví dụ:** `trip:1`, `trip:2`, `trip:50`
- **Mục đích:** Nhóm tất cả clients đang theo dõi location của một trip cụ thể

### 2. Room Lifecycle

```
Client Connection
  ↓
JWT Authentication
  ↓
Client sends 'subscribe' event
  ↓
Server validates subscription request
  ↓
Client joins room (bus:{id} or trip:{id})
  ↓
Client receives 'location:update' events
  ↓
Client sends 'unsubscribe' event (optional)
  ↓
Client leaves room
  ↓
Client disconnects (auto-leave all rooms)
```

---

## Chi Tiết Implementation

### 3. Subscribe Flow

#### 3.1. Client Request

```typescript
// Client gửi subscribe event
socket.emit('subscribe', { busId: 1 });
// hoặc
socket.emit('subscribe', { tripId: 2 });
```

#### 3.2. Server Validation

```136:193:backend/src/modules/location-event/gateways/location-event.gateway.ts
  @SubscribeMessage('subscribe')
  handleSubscribe(
    @MessageBody() data: SubscribeLocationDto,
    @ConnectedSocket() client: Socket,
  ) {
    const user = (client as AuthenticatedSocket).user;
    if (!user) {
      this.logger.warn(`Client ${client.id} attempted subscribe without auth`);
      return { error: 'Unauthorized' };
    }

    try {
      if (!data.busId && !data.tripId) {
        this.logger.warn(
          `Client ${client.id} attempted subscribe without busId or tripId`,
        );
        return { error: 'Either busId or tripId is required' };
      }

      if (data.busId && data.tripId) {
        this.logger.warn(
          `Client ${client.id} attempted subscribe with both busId and tripId`,
        );
        return { error: 'Cannot subscribe to both busId and tripId' };
      }

      if (data.busId) {
        const room = `bus:${data.busId}`;
        client.join(room);
        this.logger.log(
          `Client ${client.id} (userId: ${user.sub}) subscribed to room: ${room}`,
        );
        return {
          success: true,
          room,
          message: `Subscribed to bus ${data.busId}`,
        };
      }

      if (data.tripId) {
        const room = `trip:${data.tripId}`;
        client.join(room);
        this.logger.log(
          `Client ${client.id} (userId: ${user.sub}) subscribed to room: ${tripRoom}`,
        );
        return {
          success: true,
          room,
          message: `Subscribed to trip ${data.tripId}`,
        };
      }
    } catch (error) {
      this.logger.error(
        `Error during subscribe for client ${client.id}: ${error.message}`,
      );
      return { error: 'Failed to subscribe' };
    }
  }
```

#### 3.3. Validation Rules

1. **Authentication Check:**
   - Client phải đã authenticated (có JWT token hợp lệ)
   - Nếu không authenticated → trả về `{ error: 'Unauthorized' }`

2. **Required Field Check:**
   - Phải có ít nhất một trong hai: `busId` hoặc `tripId`
   - Nếu thiếu cả hai → trả về `{ error: 'Either busId or tripId is required' }`

3. **Mutual Exclusivity:**
   - Không được có cả `busId` và `tripId` cùng lúc
   - Nếu có cả hai → trả về `{ error: 'Cannot subscribe to both busId and tripId' }`

4. **Room Join:**
   - Nếu có `busId` → join room `bus:{busId}`
   - Nếu có `tripId` → join room `trip:{tripId}`
   - Sử dụng `client.join(room)` của Socket.IO

#### 3.4. Success Response

```typescript
{
  success: true,
  room: "bus:1" | "trip:2",
  message: "Subscribed to bus 1" | "Subscribed to trip 2"
}
```

---

### 4. Unsubscribe Flow

#### 4.1. Client Request

```typescript
// Client gửi unsubscribe event
socket.emit('unsubscribe', { busId: 1 });
// hoặc
socket.emit('unsubscribe', { tripId: 2 });
```

#### 4.2. Server Processing

```198:259:backend/src/modules/location-event/gateways/location-event.gateway.ts
  @SubscribeMessage('unsubscribe')
  handleUnsubscribe(
    @MessageBody() data: UnsubscribeLocationDto,
    @ConnectedSocket() client: Socket,
  ) {
    const user = (client as AuthenticatedSocket).user;
    if (!user) {
      this.logger.warn(
        `Client ${client.id} attempted unsubscribe without auth`,
      );
      return { error: 'Unauthorized' };
    }

    try {
      if (!data.busId && !data.tripId) {
        this.logger.warn(
          `Client ${client.id} attempted unsubscribe without busId or tripId`,
        );
        return { error: 'Either busId or tripId is required' };
      }

      if (data.busId && data.tripId) {
        this.logger.warn(
          `Client ${client.id} attempted unsubscribe with both busId and tripId`,
        );
        return { error: 'Cannot unsubscribe from both busId and tripId' };
      }

      if (data.busId) {
        const room = `bus:${data.busId}`;
        client.leave(room);
        this.logger.log(
          `Client ${client.id} (userId: ${user.sub}) unsubscribed from room: ${room}`,
        );
        return {
          success: true,
          room,
          message: `Unsubscribed from bus ${data.busId}`,
        };
      }

      if (data.tripId) {
        const room = `trip:${data.tripId}`;
        client.leave(room);
        this.logger.log(
          `Client ${client.id} (userId: ${user.sub}) unsubscribed from room: ${room}`,
        );
        return {
          success: true,
          room,
          message: `Unsubscribed from trip ${data.tripId}`,
        };
      }
    } catch (error: unknown) {
      const message =
        error instanceof Error ? error.message : JSON.stringify(error);
      this.logger.error(
        `Error during unsubscribe for client ${client.id}: ${message}`,
      );
      return { error: 'Failed to unsubscribe' };
    }
  }
```

#### 4.3. Validation Rules

Tương tự như subscribe:
- Phải authenticated
- Phải có `busId` hoặc `tripId`
- Không được có cả hai
- Sử dụng `client.leave(room)` để rời khỏi room

---

### 5. Location Update Emission

#### 5.1. Emit Logic

```265:300:backend/src/modules/location-event/gateways/location-event.gateway.ts
  emitLocationUpdate(
    busId: number,
    tripId: number | null,
    locationData: LocationUpdateDto,
  ): void {
    try {
      // Emit to bus room
      const busRoom = `bus:${busId}`;
      const busRoomClients = this.server.sockets.adapter.rooms.get(busRoom);
      if (busRoomClients && busRoomClients.size > 0) {
        this.server.to(busRoom).emit('location:update', locationData);
        this.logger.debug(
          `Emitted location update to room ${busRoom} (${busRoomClients.size} clients)`,
        );
      }

      // Emit to trip room if tripId is provided
      if (tripId !== null && tripId !== undefined) {
        const tripRoom = `trip:${tripId}`;
        const tripRoomClients = this.server.sockets.adapter.rooms.get(tripRoom);
        if (tripRoomClients && tripRoomClients.size > 0) {
          this.server.to(tripRoom).emit('location:update', locationData);
          this.logger.debug(
            `Emitted location update to room ${tripRoom} (${tripRoomClients.size} clients)`,
          );
        }
    } catch (error: unknown) {
      // Log error but don't throw to avoid crashing the caller service
      const message =
        error instanceof Error ? error.message : JSON.stringify(error);
      this.logger.error(
        `Failed to emit location update for busId=${busId}, tripId=${tripId}: ${message}`,
      );
    }
  }
```

#### 5.2. Dual Room Emission

Khi emit location update, method này có thể emit đến **2 rooms**:

1. **Bus Room (Luôn luôn):**
   - Room: `bus:{busId}`
   - Kiểm tra xem có clients trong room không
   - Nếu có → emit `location:update` event

2. **Trip Room (Nếu có tripId):**
   - Room: `trip:{tripId}`
   - Chỉ emit nếu `tripId !== null && tripId !== undefined`
   - Kiểm tra xem có clients trong room không
   - Nếu có → emit `location:update` event

#### 5.3. Client Count Check

Trước khi emit, server kiểm tra số lượng clients trong room:
```typescript
const busRoomClients = this.server.sockets.adapter.rooms.get(busRoom);
if (busRoomClients && busRoomClients.size > 0) {
  // Emit only if there are clients
}
```

**Lý do:**
- Tránh emit không cần thiết khi không có clients
- Tối ưu performance
- Log debug với số lượng clients

---

## Use Cases và Scenarios

### 6. Scenario 1: Single Bus Tracking

**Mô tả:** Client muốn theo dõi location của một bus cụ thể.

**Flow:**
```
1. Client connects với JWT token
2. Client emits: { busId: 1 }
3. Server: client.join('bus:1')
4. Server: return { success: true, room: 'bus:1', ... }
5. Khi có location update cho bus 1:
   - Server emits 'location:update' đến room 'bus:1'
   - Client nhận được update
```

**Ví dụ:**
```javascript
// Client code
socket.emit('subscribe', { busId: 1 });
socket.on('location:update', (data) => {
  console.log('Bus 1 location:', data);
});
```

### 7. Scenario 2: Trip Tracking

**Mô tả:** Client muốn theo dõi location của một trip (có thể có nhiều buses).

**Flow:**
```
1. Client connects với JWT token
2. Client emits: { tripId: 2 }
3. Server: client.join('trip:2')
4. Server: return { success: true, room: 'trip:2', ... }
5. Khi có location update cho trip 2:
   - Server emits 'location:update' đến room 'trip:2'
   - Client nhận được update
```

**Ví dụ:**
```javascript
// Client code
socket.emit('subscribe', { tripId: 2 });
socket.on('location:update', (data) => {
  console.log('Trip 2 location:', data);
});
```

### 8. Scenario 3: Multiple Subscriptions

**Mô tả:** Client muốn theo dõi nhiều buses hoặc trips.

**Lưu ý:** Client có thể subscribe nhiều lần để join nhiều rooms:

```javascript
// Subscribe to multiple buses
socket.emit('subscribe', { busId: 1 });
socket.emit('subscribe', { busId: 2 });
socket.emit('subscribe', { busId: 3 });

// Client sẽ nhận updates từ cả 3 buses
socket.on('location:update', (data) => {
  if (data.busId === 1) {
    // Handle bus 1 update
  } else if (data.busId === 2) {
    // Handle bus 2 update
  } else if (data.busId === 3) {
    // Handle bus 3 update
  }
});
```

**Lưu ý:** Mỗi lần subscribe chỉ join một room, nhưng client có thể ở nhiều rooms cùng lúc.

### 9. Scenario 4: Dual Emission (Bus + Trip)

**Mô tả:** Một location update có thể được emit đến cả bus room và trip room.

**Flow:**
```
1. TraccarWebSocketService nhận position update
2. Tạo LocationEvent với busId=1, tripId=2
3. Gọi emitLocationUpdate(1, 2, locationData)
4. Server:
   - Emit đến room 'bus:1' (nếu có clients)
   - Emit đến room 'trip:2' (nếu có clients)
5. Clients trong cả 2 rooms đều nhận được update
```

**Ví dụ:**
```typescript
// Server code (TraccarWebSocketService)
this.locationEventGateway.emitLocationUpdate(
  1,    // busId
  2,    // tripId
  locationUpdate
);

// Client A: subscribed to bus:1
// Client B: subscribed to trip:2
// Cả 2 clients đều nhận được update
```

---

## Room State Management

### 10. Room Persistence

**Socket.IO Rooms:**
- Rooms được quản lý bởi Socket.IO server
- Rooms tự động tồn tại khi có ít nhất 1 client
- Rooms tự động bị xóa khi không còn clients nào

**Không cần manual cleanup:**
- Khi client disconnect → Socket.IO tự động remove client khỏi tất cả rooms
- Không cần gọi `unsubscribe` trước khi disconnect

### 11. Room Membership

**Một client có thể:**
- Join nhiều bus rooms: `bus:1`, `bus:2`, `bus:3`
- Join nhiều trip rooms: `trip:1`, `trip:2`
- Join cả bus rooms và trip rooms cùng lúc

**Ví dụ:**
```javascript
// Client có thể subscribe nhiều rooms
socket.emit('subscribe', { busId: 1 });
socket.emit('subscribe', { busId: 2 });
socket.emit('subscribe', { tripId: 5 });

// Client sẽ nhận updates từ:
// - bus:1
// - bus:2
// - trip:5
```

### 12. Automatic Cleanup

**Khi client disconnect:**
- Socket.IO tự động remove client khỏi tất cả rooms
- Không cần gọi `unsubscribe` trước khi disconnect
- `handleDisconnect()` hook chỉ log, không cần cleanup manual

```107:114:backend/src/modules/location-event/gateways/location-event.gateway.ts
  handleDisconnect(client: Socket) {
    const user = (client as AuthenticatedSocket).user;
    if (user) {
      this.logger.log(`Client ${client.id} disconnected (userId: ${user.sub})`);
    } else {
      this.logger.log(`Client ${client.id} disconnected (unauthenticated)`);
    }
  }
```

---

## Performance và Optimization

### 13. Client Count Check

**Tối ưu:** Kiểm tra số lượng clients trước khi emit:

```typescript
const busRoomClients = this.server.sockets.adapter.rooms.get(busRoom);
if (busRoomClients && busRoomClients.size > 0) {
  // Only emit if there are clients
  this.server.to(busRoom).emit('location:update', locationData);
}
```

**Lợi ích:**
- Tránh emit không cần thiết khi không có clients
- Giảm CPU và network overhead
- Log debug với số lượng clients

### 14. Error Handling

**Non-blocking errors:**
- Nếu emit fails → log error nhưng không throw
- Tránh crash caller service (e.g., TraccarWebSocketService)

```292:299:backend/src/modules/location-event/gateways/location-event.gateway.ts
    } catch (error: unknown) {
      // Log error but don't throw to avoid crashing the caller service
      const message =
        error instanceof Error ? error.message : JSON.stringify(error);
      this.logger.error(
        `Failed to emit location update for busId=${busId}, tripId=${tripId}: ${message}`,
      );
    }
```

---

## Security và Authentication

### 15. JWT Authentication

**Required cho tất cả operations:**
- Subscribe: Phải có JWT token hợp lệ
- Unsubscribe: Phải có JWT token hợp lệ
- Connection: Phải có JWT token hợp lệ

**Token sources:**
1. Query parameter: `?token=JWT_TOKEN`
2. Authorization header: `Bearer JWT_TOKEN`

**Validation:**
- Verify token với `JWT_SECRET`
- Attach user info vào socket: `(client as AuthenticatedSocket).user`
- Nếu invalid → disconnect client

### 16. Authorization

**Hiện tại:**
- Không có authorization check (chỉ có authentication)
- Bất kỳ authenticated user nào cũng có thể subscribe bất kỳ bus/trip nào

**Có thể cải thiện:**
- Thêm authorization check dựa trên user role
- Kiểm tra user có quyền xem bus/trip không
- Ví dụ: Parent chỉ có thể subscribe bus của con mình

---

## Monitoring và Logging

### 17. Logging Events

**Subscribe/Unsubscribe:**
```typescript
this.logger.log(
  `Client ${client.id} (userId: ${user.sub}) subscribed to room: ${room}`
);
```

**Emit:**
```typescript
this.logger.debug(
  `Emitted location update to room ${busRoom} (${busRoomClients.size} clients)`
);
```

**Connection/Disconnection:**
```typescript
this.logger.log(
  `Client ${client.id} connected (userId: ${payload.sub}, email: ${payload.email})`
);
```

### 18. Debug Information

**Emit logs bao gồm:**
- Room name
- Số lượng clients trong room
- BusId và TripId

**Useful cho:**
- Debugging subscription issues
- Monitoring room activity
- Performance analysis

---

## Limitations và Considerations

### 19. Current Limitations

1. **No Room Persistence:**
   - Rooms không được lưu vào database
   - Không thể track subscriptions sau khi server restart

2. **No Subscription History:**
   - Không lưu lịch sử subscriptions
   - Không thể biết client đã subscribe những gì

3. **No Authorization:**
   - Chỉ có authentication, không có authorization
   - Bất kỳ user nào cũng có thể subscribe bất kỳ bus/trip nào

4. **No Room Metadata:**
   - Không lưu metadata về rooms (creation time, last activity, etc.)

### 20. Potential Improvements

1. **Subscription Persistence:**
   - Lưu subscriptions vào database
   - Restore subscriptions sau khi reconnect

2. **Authorization Layer:**
   - Kiểm tra quyền trước khi subscribe
   - Parent chỉ có thể subscribe bus của con mình

3. **Room Analytics:**
   - Track số lượng clients per room
   - Monitor room activity
   - Alert khi room có quá nhiều clients

4. **Batch Operations:**
   - Subscribe nhiều buses/trips trong một request
   - Unsubscribe tất cả trong một request

---

## Tổng Kết

### Room Management Features

1. **Dual Room Types:**
   - Bus rooms: `bus:{busId}`
   - Trip rooms: `trip:{tripId}`

2. **Flexible Subscriptions:**
   - Client có thể subscribe nhiều rooms
   - Client có thể subscribe cả bus và trip rooms

3. **Automatic Cleanup:**
   - Socket.IO tự động cleanup khi client disconnect
   - Không cần manual unsubscribe

4. **Performance Optimized:**
   - Chỉ emit khi có clients
   - Client count check trước khi emit

5. **Secure:**
   - JWT authentication required
   - User info attached to socket

### Room Lifecycle

```
Connection → Authentication → Subscribe → Join Room → Receive Updates → Unsubscribe → Leave Room → Disconnect
```

### Key Methods

- `handleSubscribe()` - Join room
- `handleUnsubscribe()` - Leave room
- `emitLocationUpdate()` - Emit to rooms
- `handleConnection()` - Authenticate
- `handleDisconnect()` - Log disconnect

