## Phân tích LocationEvent trong hệ thống School Bus

### A. Tổng quan

**LocationEvent** là bảng lưu các sự kiện vị trí GPS của xe bus trong hệ thống. Mỗi bản ghi là một điểm vị trí tại một thời điểm, kèm thông tin tốc độ, hướng di chuyển.

### B. Cấu trúc dữ liệu

#### 1. Schema Database (Prisma)

```186:199:backend/prisma/schema.prisma
model LocationEvent {
  id        Int     @id @default(autoincrement())
  tripId    Int?
  busId     Int
  timestamp DateTime @default(now())
  latitude  Decimal
  longitude Decimal
  speedKph  Float?
  heading   Float?
  source    LocationSource @default(device)
  
  trip Trip? @relation(fields: [tripId], references: [id], onDelete: SetNull)
  bus  Bus   @relation(fields: [busId], references: [id], onDelete: Cascade)
}
```

**Các trường:**
- `id`: ID tự tăng
- `tripId`: ID chuyến (tùy chọn, nullable)
- `busId`: ID xe bus (bắt buộc)
- `timestamp`: Thời điểm ghi nhận
- `latitude`, `longitude`: Tọa độ GPS
- `speedKph`: Tốc độ (km/h, tùy chọn)
- `heading`: Hướng di chuyển (độ, tùy chọn)
- `source`: Nguồn dữ liệu (`device` hoặc `gateway`)

#### 2. Enum LocationSource

```247:250:backend/prisma/schema.prisma
enum LocationSource {
  device
  gateway
}
```

- `device`: Từ thiết bị GPS trực tiếp
- `gateway`: Từ Traccar gateway (đồng bộ qua API)

### C. Luồng hoạt động

#### 1. Luồng đồng bộ từ Traccar (chính)

```mermaid
sequenceDiagram
    participant GPS as GPS Device
    participant Traccar as Traccar Server
    participant Cron as TraccarSyncService<br/>(Cron mỗi phút)
    participant DB as PostgreSQL
    participant Bus as Bus Table

    GPS->>Traccar: Gửi vị trí (TCP/UDP)
    Note over Traccar: Lưu Position trong DB
    
    loop Mỗi phút
        Cron->>Traccar: GET /api/positions?from=lastSync&to=now
        Traccar-->>Cron: Danh sách Position[]
        
        loop Mỗi Position
            Cron->>DB: Tìm Bus theo traccarDeviceId
            alt Bus tồn tại
                Cron->>DB: Tạo LocationEvent
                Note over DB: source = 'gateway'<br/>speedKph = speed * 1.852<br/>(chuyển từ knots)
                Cron->>Bus: Cập nhật currentLat/Lng<br/>và lastUpdated
            else Bus không tồn tại
                Cron->>Cron: Log warning, bỏ qua
            end
        end
        
        Cron->>DB: Lưu lastSync time
    end
```

**Chi tiết trong code:**

```23:105:backend/src/modules/traccar/traccar-sync.service.ts
  @Cron(CronExpression.EVERY_MINUTE)
  async syncPositions(): Promise<void> {
    const now = new Date();
    const lastSync = await this.getLastSyncTime();

    try {
      const positions = await this.traccarService.getPositions({
        from: lastSync?.toISOString(),
        to: now.toISOString(),
      });

      if (!positions.length) {
        this.logger.debug('No new positions from Traccar');
        await this.setLastSyncTime(now);
        return;
      }

      this.logger.log(`Received ${positions.length} positions from Traccar`);

      for (const position of positions) {
        const bus = await this.prisma.bus.findFirst({
          where: {
            traccarDeviceId: position.deviceId,
          },
        });

        if (!bus) {
          this.logger.warn(
            `No bus mapping found for Traccar deviceId=${position.deviceId}. Position skipped. Consider running device sync or manually mapping this device to a bus.`,
          );
          continue;
        }

        // Validate position data - only process valid positions
        if (position.valid === false) {
          this.logger.debug(
            `Skipping invalid position for deviceId=${position.deviceId}`,
          );
          continue;
        }

        const timestamp =
          (position.serverTime && new Date(position.serverTime)) ||
          (position.fixTime && new Date(position.fixTime)) ||
          (position.deviceTime && new Date(position.deviceTime)) ||
          now;

        // Convert speed from knots to km/h (Traccar API returns speed in knots)
        // 1 knot = 1.852 km/h
        const speedKph =
          position.speed !== undefined && position.speed !== null
            ? position.speed * 1.852
            : undefined;

        await this.prisma.locationEvent.create({
          data: {
            busId: bus.id,
            timestamp,
            latitude: position.latitude,
            longitude: position.longitude,
            speedKph,
            heading: position.course ?? undefined,
            source: LocationSource.gateway,
          },
        });

        // Optionally update current bus coordinates for quick access
        await this.prisma.bus.update({
          where: { id: bus.id },
          data: {
            currentLat: position.latitude,
            currentLng: position.longitude,
            lastUpdated: timestamp,
          },
        });
      }

      await this.setLastSyncTime(now);
    } catch (error) {
      // Do not update lastSync on failure so that missing window can be filled later
      this.logger.error('Failed to sync positions from Traccar', error);
    }
  }
```

**Các bước:**
1. Cron chạy mỗi phút (`@Cron(CronExpression.EVERY_MINUTE)`)
2. Lấy `lastSync` từ `IntegrationState`
3. Gọi Traccar API lấy positions từ `lastSync` đến hiện tại
4. Với mỗi position:
   - Tìm Bus theo `traccarDeviceId`
   - Bỏ qua nếu không hợp lệ hoặc không có mapping
   - Chuyển tốc độ từ knots sang km/h (× 1.852)
   - Tạo `LocationEvent` với `source = 'gateway'`
   - Cập nhật `Bus.currentLat`, `Bus.currentLng`, `Bus.lastUpdated`
5. Lưu `lastSync` mới

#### 2. Luồng tạo LocationEvent qua API (thủ công)

```34:40:backend/src/modules/location-event/location-event.controller.ts
  @Post()
  @ApiOperation({ summary: 'Create location event' })
  @ApiResponse({ status: 201, type: LocationEventResponseDto })
  create(@Body() createLocationEventDto: CreateLocationEventDto) {
    return this.locationEventService.create(createLocationEventDto);
  }
```

- Chỉ Admin có quyền (`@Roles(UserRoleEnum.admin)`)
- Dùng khi cần tạo thủ công hoặc từ nguồn khác (ví dụ: app driver)

#### 3. Luồng truy vấn LocationEvent

**a) Truy vấn không phân trang:**

```41:46:backend/src/modules/location-event/location-event.controller.ts
  @Get()
  @ApiOperation({ summary: 'Get all location events (non-paginated)' })
  @ApiResponse({ status: 200, type: [LocationEventResponseDto] })
  findAll(@Query() query: QueryLocationEventDto) {
    return this.locationEventService.findAll(query);
  }
```

**b) Truy vấn có phân trang:**

```48:53:backend/src/modules/location-event/location-event.controller.ts
  @Get('paginated')
  @ApiOperation({ summary: 'Get all location events (paginated)' })
  @ApiResponse({ status: 200, type: PageableLocationEventResponseDto })
  findAllPaginated(@Query() query: PaginatedQueryLocationEventDto) {
    return this.locationEventService.findAllWithPagination(query);
  }
```

**Các filter hỗ trợ:**

```12:49:backend/src/modules/location-event/dto/query-location-event.dto.ts
export class QueryLocationEventDto {
  @ApiPropertyOptional()
  @IsOptional()
  @IsInt()
  tripId?: number;

  @ApiPropertyOptional()
  @IsOptional()
  @IsInt()
  busId?: number;

  @ApiPropertyOptional({ enum: LocationSourceEnum })
  @IsOptional()
  @IsEnum(LocationSourceEnum)
  source?: LocationSourceEnum;

  @ApiPropertyOptional()
  @IsOptional()
  @IsDateString()
  timestampFrom?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsDateString()
  timestampTo?: string;

  @ApiPropertyOptional()
  @IsOptional()
  @IsNumber()
  @Type(() => Number)
  speedMin?: number;

  @ApiPropertyOptional()
  @IsOptional()
  @IsNumber()
  @Type(() => Number)
  speedMax?: number;
}
```

### D. Mục đích sử dụng

1. Theo dõi vị trí realtime
   - Hiển thị vị trí trên bản đồ
   - Cập nhật `Bus.currentLat/Lng` để truy vấn nhanh

2. Lịch sử di chuyển
   - Truy vấn theo `tripId` để xem hành trình
   - Phân tích tốc độ, thời gian

3. Phân tích và báo cáo
   - Tính quãng đường, thời gian
   - Phát hiện vi phạm tốc độ
   - Đánh giá hiệu suất

4. Liên kết với Trip
   - `tripId` có thể null (xe chưa có chuyến)
   - Khi có chuyến, gắn `tripId` để nhóm theo chuyến

### E. Mối quan hệ với các entity khác

1. Bus (bắt buộc)
   - Mỗi LocationEvent thuộc một Bus
   - Xóa cascade khi xóa Bus
   - Cập nhật `Bus.currentLat/Lng` khi có event mới

2. Trip (tùy chọn)
   - Có thể gắn với một Trip
   - Xóa Trip thì `tripId` = null (SetNull)

### F. Đặc điểm kỹ thuật

1. Chuyển đổi đơn vị
   - Traccar trả về tốc độ theo knots
   - Hệ thống lưu km/h: `speedKph = position.speed * 1.852`

2. Xử lý timestamp
   - Ưu tiên: `serverTime` → `fixTime` → `deviceTime` → `now()`

3. Validation
   - Chỉ xử lý position hợp lệ (`position.valid === true`)
   - Bỏ qua nếu không có Bus mapping

4. Error handling
   - Không cập nhật `lastSync` khi lỗi để đồng bộ lại sau
   - Log lỗi, không dừng toàn bộ quá trình

### G. Tối ưu hóa

1. Cập nhật Bus.currentLat/Lng
   - Giảm truy vấn khi cần vị trí mới nhất
   - Không cần join LocationEvent

2. Lưu lastSync
   - Tránh trùng lặp
   - Đồng bộ tăng dần

3. Cron mỗi phút
   - Cân bằng độ trễ và tải hệ thống
   - Có thể điều chỉnh theo nhu cầu

### H. Realtime WebSocket Updates

#### 1. Luồng WebSocket Realtime từ Traccar

```mermaid
sequenceDiagram
    participant GPS as GPS Device
    participant Traccar as Traccar Server
    participant WS as TraccarWebSocketService
    participant Throttle as LocationThrottleService
    participant Gateway as LocationEventGateway
    participant Client as WebSocket Client
    participant DB as PostgreSQL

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

**Chi tiết trong code:**

```470:520:backend/src/modules/traccar/traccar-websocket.service.ts
      // Convert speed from knots to km/h (same logic as cron sync)
      const speedKph =
        position.speed !== undefined && position.speed !== null
          ? position.speed * 1.852
          : undefined;

      await this.prisma.locationEvent.create({
        data: {
          busId: bus.id,
          timestamp,
          latitude: position.latitude,
          longitude: position.longitude,
          speedKph,
          heading: position.course ?? undefined,
          source: LocationSource.gateway,
        },
      });

      await this.prisma.bus.update({
        where: { id: bus.id },
        data: {
          currentLat: position.latitude,
          currentLng: position.longitude,
          lastUpdated: timestamp,
        },
      });

      // Emit realtime location update to subscribed clients via WebSocket gateway
      // Use throttling to prevent overwhelming clients with too frequent updates
      try {
        if (this.locationThrottleService.shouldEmit(bus.id, timestamp)) {
          // Build LocationUpdateDto payload
          const locationUpdate: LocationUpdateDto = {
            busId: bus.id,
            tripId: null, // TODO: Map to active trip if available
            latitude: position.latitude,
            longitude: position.longitude,
            speedKph: speedKph ?? null,
            heading: position.course ?? null,
            timestamp: timestamp.toISOString(),
          };

          // Emit to WebSocket gateway (will broadcast to subscribed clients)
          this.locationEventGateway.emitLocationUpdate(
            bus.id,
            null, // tripId is null for now
            locationUpdate,
          );
        }
      } catch (error) {
        // Log warning but don't throw to avoid crashing WebSocket processing
        const message =
          error instanceof Error ? error.message : String(error);
        this.logger.warn(
          `Failed to emit location update for busId=${bus.id}: ${message}`,
        );
      }
```

#### 2. LocationEventGateway

**Namespace:** `/location-events`

**Events:**

- **`subscribe`**: Client đăng ký nhận updates cho một bus hoặc trip
  - Payload: `{ busId?: number, tripId?: number }` (mutually exclusive)
  - Response: `{ success: true, room: string, message: string }`
  - Client sẽ join room `bus:{id}` hoặc `trip:{id}`

- **`unsubscribe`**: Client hủy đăng ký
  - Payload: `{ busId?: number, tripId?: number }`
  - Response: `{ success: true, room: string, message: string }`

- **`location:update`** (server → client): Server phát location update
  - Payload: `LocationUpdateDto` với các trường:
    - `busId: number`
    - `tripId?: number | null`
    - `latitude: number`
    - `longitude: number`
    - `speedKph?: number | null`
    - `heading?: number | null`
    - `timestamp: string` (ISO 8601)

**Authentication:** Client phải gửi JWT token trong query param `token` hoặc `Authorization: Bearer <token>` header.

#### 3. LocationThrottleService

**Mục đích:** Giới hạn tần suất emit realtime để tránh spam WebSocket và quá tải client/server.

**Cơ chế:**
- Lưu `lastEmitAt` trong memory (Map<busId, timestamp>)
- Mỗi lần có vị trí mới, kiểm tra:
  - Nếu đã quá N mili-giây (mặc định 2000ms) kể từ `lastEmitAt` → cho phép emit
  - Nếu chưa đủ thời gian → chặn emit (throttle)
- Cấu hình qua env: `LOCATION_EMIT_MIN_INTERVAL_MS` (default: 2000ms)

**Lợi ích:**
- Đảm bảo "mỗi bus chỉ emit tối đa 1 bản tin / X giây"
- Giảm số lượng event gửi tới client, tránh nghẽn mạng
- Logic throttling tập trung, dễ test và tái sử dụng

### I. Kết luận

LocationEvent là module cốt lõi để:
- Lưu trữ lịch sử vị trí GPS
- Hỗ trợ theo dõi realtime qua WebSocket
- Tích hợp với Traccar (cron sync + WebSocket realtime)
- Liên kết với Trip và Bus

**Luồng chính:**
1. **Cron sync (mỗi phút):** GPS Device → Traccar Server → TraccarSyncService (cron) → LocationEvent → Bus update
2. **Realtime WebSocket:** GPS Device → Traccar Server → TraccarWebSocketService → LocationEvent → Bus update → LocationThrottleService → LocationEventGateway → WebSocket Client