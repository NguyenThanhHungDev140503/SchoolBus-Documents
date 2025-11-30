# Phân Tích Module Traccar

## Tổng Quan

Module `traccar` là module tích hợp với hệ thống Traccar GPS tracking, cung cấp các chức năng:
- Quản lý devices (thiết bị GPS) từ Traccar
- Lấy vị trí (positions) từ Traccar
- Đồng bộ devices với database nội bộ
- Nhận real-time location updates qua WebSocket

---

## Cấu Trúc Module

### 1. **TraccarModule** (`traccar.module.ts`)

**Chức năng:**
- Đăng ký module với NestJS
- Export `TraccarService` để các module khác có thể sử dụng
- Import dependencies: `HttpModule`, `PrismaModule`, `LocationEventModule`

**Exports:**
```typescript
exports: [TraccarService]
```

**Providers:**
- `TraccarService` - Service chính để tương tác với Traccar API
- `TraccarSyncService` - Service đồng bộ devices (cron job)
- `TraccarWebSocketService` - Service quản lý WebSocket connection

**Controllers:**
- `TraccarController` - REST API endpoints

---

## 2. **TraccarService** (`traccar.service.ts`)

### Chức Năng Chính

Service này là **core service** của module, cung cấp các method để tương tác với Traccar API qua HTTP.

### Public Methods (Có thể sử dụng từ module khác)

#### 2.1. `getDevices(): Promise<TraccarDevice[]>`
- **Mô tả:** Lấy danh sách tất cả devices từ Traccar
- **Endpoint:** `GET /api/devices`
- **Trả về:** Mảng các device objects
- **Sử dụng:** Được sử dụng bởi `TraccarSyncService` để đồng bộ devices

#### 2.2. `getPositions(params): Promise<TraccarPosition[]>`
- **Mô tả:** Lấy danh sách positions từ Traccar với các filter options
- **Endpoint:** `GET /api/positions`
- **Parameters:**
  - `deviceId?: number` - Lọc theo device ID
  - `from?: string` - Thời gian bắt đầu (ISO 8601)
  - `to?: string` - Thời gian kết thúc (ISO 8601)
  - `id?: number | number[]` - Lọc theo position ID(s)
- **Trả về:** Mảng các position objects
- **Lưu ý:** Nếu chỉ có `deviceId` mà không có time range, mặc định sẽ lấy 7 ngày gần nhất

#### 2.3. `createDevice(deviceData): Promise<TraccarDevice>`
- **Mô tả:** Tạo device mới trong Traccar
- **Endpoint:** `POST /api/devices`
- **Parameters:**
  - `name: string` - Tên device
  - `uniqueId: string` - Unique identifier (bắt buộc, phải unique)
  - `model?: string` - Model của device (optional)
- **Trả về:** Device object đã được tạo

#### 2.4. `getLatestPosition(deviceId): Promise<TraccarPosition | null>`
- **Mô tả:** Lấy vị trí mới nhất của một device (convenience method)
- **Logic:** 
  - Tự động lấy positions trong 24 giờ gần nhất
  - Sắp xếp theo thời gian (mới nhất trước)
  - Trả về position đầu tiên hoặc `null` nếu không có
- **Trả về:** Position object hoặc `null`

### Authentication

Service hỗ trợ 2 phương thức xác thực:
1. **Token-based:** Sử dụng `TRACCAR_TOKEN` (Bearer token)
2. **Basic Auth:** Sử dụng `TRACCAR_USERNAME` và `TRACCAR_PASSWORD`

Ưu tiên token-based nếu có.

### Configuration

Các biến môi trường cần thiết:
- `TRACCAR_BASE_URL` - Base URL của Traccar server (default: `https://demo.traccar.org`)
- `TRACCAR_TOKEN` - Token để xác thực (ưu tiên)
- `TRACCAR_USERNAME` - Username cho Basic Auth
- `TRACCAR_PASSWORD` - Password cho Basic Auth

---

## 3. **TraccarController** (`traccar.controller.ts`)

### REST API Endpoints

Tất cả endpoints yêu cầu quyền **ADMIN** (`@Roles(UserRole.admin)`).

#### 3.1. `GET /traccar/devices`
- **Mô tả:** Lấy danh sách devices từ Traccar
- **Response:** `TraccarDeviceDto[]`
- **Swagger:** Có documentation

#### 3.2. `GET /traccar/positions`
- **Mô tả:** Lấy danh sách positions từ Traccar
- **Query Parameters:** 
  - `deviceId?: number`
  - `from?: string` (ISO 8601)
  - `to?: string` (ISO 8601)
  - `id?: number | number[]`
- **Response:** `TraccarPositionDto[]`
- **Swagger:** Có documentation

#### 3.3. `POST /traccar/devices`
- **Mô tả:** Tạo device mới trong Traccar
- **Body:** `CreateDeviceDto`
- **Response:** `TraccarDeviceDto`
- **Swagger:** Có documentation

---

## 4. **TraccarSyncService** (`traccar-sync.service.ts`)

### Chức Năng

Service này chạy **cron job** để đồng bộ devices từ Traccar với database nội bộ.

### Cron Job

- **Schedule:** Mỗi 10 phút (`@Cron(CronExpression.EVERY_10_MINUTES)`)
- **Method:** `syncDevices()`

### Logic Đồng Bộ

1. **Lấy devices từ Traccar:** Sử dụng `TraccarService.getDevices()`
2. **Kiểm tra mapping:** 
   - Tìm bus trong database có `traccarDeviceId` trùng với device ID
   - Nếu có mapping → log và đếm
   - Nếu không có mapping → log warning (cần admin map thủ công)
3. **Xử lý orphaned mappings:**
   - Tìm các bus có `traccarDeviceId` nhưng device không còn tồn tại trong Traccar
   - Xóa mapping (set `traccarDeviceId = null`)
4. **Lưu sync state:** Lưu vào `IntegrationState` table với key `traccar:devices:lastSync`

### Metadata Lưu Trữ

Lưu vào `IntegrationState`:
```typescript
{
  lastSync: string, // ISO timestamp
  devicesCount: number,
  mappingsUpdated: number,
  unmappedDevices: number,
  orphanedMappings: number
}
```

---

## 5. **TraccarWebSocketService** (`traccar-websocket.service.ts`)

### Chức Năng

Service này quản lý **WebSocket connection** với Traccar để nhận real-time position updates.

### Lifecycle

- **onModuleInit:** Tự động kết nối WebSocket khi module khởi động
- **onModuleDestroy:** Đóng connection khi module bị destroy

### Configuration

- **Enable/Disable:** Kiểm soát qua `TRACCAR_WS_ENABLED` (default: `true`)
- **Authentication:** Sử dụng `TRACCAR_TOKEN` để tạo session cookie

### Connection Flow

1. **Tạo Session Cookie:**
   - Gọi `GET /api/session?token=USER_TOKEN`
   - Lấy `JSESSIONID` cookie từ response

2. **Kết Nối WebSocket:**
   - URL: `ws://` hoặc `wss://` (tự động convert từ http/https)
   - Endpoint: `/api/socket`
   - Headers: `Cookie: JSESSIONID=...`

3. **Heartbeat:**
   - Ping mỗi 30 giây
   - Timeout: 45 giây
   - Nếu timeout → force reconnect

4. **Reconnect Logic:**
   - Exponential backoff: 5s → 10s → 20s → ... → max 60s
   - Tự động reconnect khi connection bị đóng

### Xử Lý Messages

Khi nhận được WebSocket message:

1. **Parse JSON:** Parse message thành `TraccarWebSocketMessage`
2. **Xử lý positions:**
   - Bỏ qua positions không hợp lệ (`valid === false`)
   - Tìm bus mapping qua `traccarDeviceId`
   - **Throttling:** Chỉ lưu position nếu cách position trước ít nhất 5 giây (tránh spam DB)
3. **Lưu vào Database:**
   - Tạo `LocationEvent` với `source = LocationSource.gateway`
   - Update `Bus.currentLat`, `Bus.currentLng`, `Bus.lastUpdated`
4. **Emit Real-time Update:**
   - Sử dụng `LocationEventGateway.emitLocationUpdate()`
   - Có throttling để tránh spam clients
5. **Lưu timestamp:** Lưu vào `IntegrationState` với key `traccar:ws:lastMessage`

### Throttling

- **Database:** Minimum 5 giây giữa các positions của cùng một bus
- **WebSocket Gateway:** Sử dụng `LocationThrottleService` để throttle emissions

---

## Cách Module Khác Sử Dụng TraccarModule

### Import Module

```typescript
import { TraccarModule } from './modules/traccar/traccar.module';

@Module({
  imports: [TraccarModule],
  // ...
})
export class YourModule {}
```

### Inject TraccarService

```typescript
import { TraccarService } from './modules/traccar/traccar.service';

@Injectable()
export class YourService {
  constructor(private readonly traccarService: TraccarService) {}

  async someMethod() {
    // Sử dụng các public methods
    const devices = await this.traccarService.getDevices();
    const positions = await this.traccarService.getPositions({ deviceId: 1 });
    const latestPos = await this.traccarService.getLatestPosition(1);
  }
}
```

### Các Method Có Thể Sử Dụng

1. ✅ `getDevices()` - Lấy danh sách devices
2. ✅ `getPositions(params)` - Lấy positions với filters
3. ✅ `createDevice(deviceData)` - Tạo device mới
4. ✅ `getLatestPosition(deviceId)` - Lấy vị trí mới nhất

### Lưu Ý

- `TraccarSyncService` và `TraccarWebSocketService` là **internal services**, không được export
- Chỉ có `TraccarService` được export và có thể inject vào module khác
- REST API endpoints chỉ dành cho **ADMIN** role

---

## Dependencies

### Internal Dependencies

- `PrismaService` - Database operations
- `LocationEventModule` - Tạo location events và emit WebSocket updates
- `HttpModule` (NestJS Axios) - HTTP requests đến Traccar API

### External Dependencies

- `@nestjs/axios` - HTTP client
- `ws` - WebSocket client
- `axios` - HTTP requests

---

## Data Flow

### 1. Device Sync Flow

```
TraccarSyncService (Cron every 10 min)
  ↓
TraccarService.getDevices()
  ↓
Traccar API
  ↓
Compare with Bus.traccarDeviceId
  ↓
Update mappings / Log warnings
```

### 2. Real-time Position Flow

```
Traccar WebSocket
  ↓
TraccarWebSocketService.handleWebSocketMessage()
  ↓
Find Bus by traccarDeviceId
  ↓
Create LocationEvent (source: gateway)
  ↓
Update Bus.currentLat, Bus.currentLng
  ↓
Emit via LocationEventGateway (with throttling)
```

### 3. Manual API Call Flow

```
Client Request
  ↓
TraccarController
  ↓
TraccarService method
  ↓
Traccar API
  ↓
Response to Client
```

---

## Tổng Kết

### Module Cung Cấp

1. **TraccarService** (exported):
   - `getDevices()` - Lấy devices
   - `getPositions()` - Lấy positions
   - `createDevice()` - Tạo device
   - `getLatestPosition()` - Lấy vị trí mới nhất

2. **REST API Endpoints** (admin only):
   - `GET /traccar/devices`
   - `GET /traccar/positions`
   - `POST /traccar/devices`

### Module Thực Hiện

1. **Đồng bộ devices** (cron job mỗi 10 phút)
2. **Nhận real-time positions** (WebSocket)
3. **Lưu location events** vào database
4. **Emit real-time updates** qua WebSocket gateway

### Module Khác Có Thể

- Import `TraccarModule` vào module của mình
- Inject `TraccarService` để sử dụng các public methods
- Sử dụng REST API endpoints (nếu có quyền admin)
- Nhận real-time location updates qua `LocationEventGateway` (nếu subscribe)

