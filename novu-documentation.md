# Tài Liệu Chi Tiết về Novu - 4 Cấp Độ

## Mục Lục
1. [Junior Level](#junior-level)
2. [Middle Level](#middle-level)
3. [Senior Level](#senior-level)
4. [Principal Level](#principal-level)

---

## Junior Level

### 1. Giới Thiệu về Novu

**Novu** là một nền tảng thông báo mã nguồn mở (open-source) giúp bạn dễ dàng thêm khả năng gửi thông báo vào ứng dụng của mình qua nhiều kênh khác nhau như:
- **In-App Notifications**: Thông báo trong ứng dụng
- **Email**: Gửi email
- **SMS**: Gửi tin nhắn SMS
- **Push Notifications**: Thông báo đẩy trên mobile/web
- **Chat**: Tích hợp với các nền tảng chat như Slack, Discord

### 2. Cài Đặt Cơ Bản

#### 2.1. Tạo Tài Khoản Novu

1. Truy cập [https://novu.co](https://novu.co)
2. Đăng ký tài khoản miễn phí
3. Lấy **Application Identifier** và **API Key** từ dashboard

#### 2.2. Cài Đặt SDK cho React

```bash
npm install @novu/react
```

#### 2.3. Cấu Hình Cơ Bản

```typescript
// App.tsx
import { NovuProvider } from '@novu/react';
import { Inbox } from '@novu/react';

function App() {
  return (
    <NovuProvider
      applicationIdentifier="YOUR_APPLICATION_IDENTIFIER"
      subscriberId="USER_ID"
      subscriberHash="USER_HASH"
    >
      <div className="App">
        <h1>My App</h1>
        <Inbox />
      </div>
    </NovuProvider>
  );
}

export default App;
```

**Giải thích:**
- `NovuProvider`: Component wrapper cung cấp context cho toàn bộ ứng dụng
- `applicationIdentifier`: ID ứng dụng của bạn từ Novu dashboard
- `subscriberId`: ID duy nhất của người dùng trong hệ thống của bạn
- `subscriberHash`: Hash bảo mật để xác thực người dùng (tạo từ backend)
- `<Inbox />`: Component hiển thị danh sách thông báo

### 3. Tích Hợp Đơn Giản với Backend

#### 3.1. Cài Đặt Server SDK

```bash
npm install @novu/api
```

#### 3.2. Khởi Tạo Novu Client

```typescript
// backend/services/novu.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export default novu;
```

#### 3.3. Tạo Subscriber

```typescript
// backend/controllers/user.controller.ts
import novu from '../services/novu.service';

async function createUser(userData: any) {
  // Tạo user trong database của bạn
  const user = await User.create(userData);
  
  // Tạo subscriber trong Novu
  await novu.subscribers.identify(user.id, {
    email: user.email,
    firstName: user.firstName,
    lastName: user.lastName,
  });
  
  return user;
}
```

**Giải thích:**
- `subscribers.identify()`: Tạo hoặc cập nhật thông tin subscriber trong Novu
- Tham số đầu tiên là `subscriberId` (thường là user ID)
- Tham số thứ hai là thông tin của subscriber

#### 3.4. Gửi Thông Báo Đơn Giản

```typescript
// backend/controllers/notification.controller.ts
import novu from '../services/novu.service';

async function sendWelcomeEmail(userId: string) {
  await novu.trigger('welcome-email', {
    to: {
      subscriberId: userId,
    },
    payload: {
      name: 'John Doe',
    },
  });
}
```

**Giải thích:**
- `trigger()`: Kích hoạt một workflow đã được tạo trong Novu dashboard
- `'welcome-email'`: Tên của workflow (phải được tạo trước trong dashboard)
- `to`: Đối tượng nhận thông báo
- `payload`: Dữ liệu động để điền vào template

### 3.4.1. Message Broker là gì?

**Message Broker** (hay còn gọi là **Message Queue**, **Message Middleware**) là một phần mềm trung gian giúp các ứng dụng giao tiếp với nhau thông qua việc gửi và nhận messages (tin nhắn).

#### Khái Niệm Cơ Bản

**Message Broker hoạt động như một "bưu điện":**

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│  Producer   │ ──────> │   Message    │ ──────> │  Consumer   │
│  (Gửi)      │         │    Broker    │         │  (Nhận)     │
└─────────────┘         └──────────────┘         └─────────────┘
```

**Ví dụ thực tế:**
- **Producer**: Backend service gửi notification
- **Message Broker**: Redis, RabbitMQ, Kafka (lưu trữ messages)
- **Consumer**: Worker service xử lý và gửi notification

#### Tại Sao Cần Message Broker?

**1. Decoupling (Tách rời):**
```typescript
// ❌ KHÔNG có Message Broker: Tight coupling
async function createOrder(orderData: any) {
  const order = await Order.create(orderData);
  
  // Phải gọi trực tiếp - nếu service down thì fail
  await sendEmail(order.userId, 'Order created');
  await sendSMS(order.userId, 'Order created');
  await updateInventory(order.items);
  await sendNotification(order.userId, 'Order created');
  
  return order;
}

// ✅ CÓ Message Broker: Loose coupling
async function createOrder(orderData: any) {
  const order = await Order.create(orderData);
  
  // Chỉ cần publish message - không cần biết ai sẽ xử lý
  await messageBroker.publish('order.created', {
    orderId: order.id,
    userId: order.userId,
    items: order.items,
  });
  
  return order; // Trả về ngay, không cần đợi
}
```

**2. Asynchronous Processing (Xử lý bất đồng bộ):**
- Backend không cần đợi notification được gửi xong
- Có thể xử lý hàng nghìn notifications mà không block

**3. Reliability (Độ tin cậy):**
- Messages được lưu trong broker
- Nếu consumer down, messages vẫn còn, có thể retry sau

**4. Scalability (Khả năng mở rộng):**
- Có thể thêm nhiều workers để xử lý messages
- Load balancing tự động

#### Các Message Broker Phổ Biến

| Message Broker | Use Case | Đặc điểm |
|---------------|----------|----------|
| **Redis** | Simple pub-sub, caching | ⚡ Nhanh, đơn giản<br>⚠️ Không persistent mặc định |
| **RabbitMQ** | Traditional message queue | ✅ Reliable, durable<br>✅ Hỗ trợ nhiều patterns |
| **Apache Kafka** | High-throughput, event streaming | 🚀 Rất nhanh, scale tốt<br>📊 Event streaming |
| **Amazon SQS** | Cloud-native | ☁️ Managed service<br>💰 Pay per use |
| **Bull (Redis-based)** | Job queue cho Node.js | 🎯 Dễ dùng với Node.js<br>✅ Built-in retry, delay |

#### Ví Dụ Cụ Thể: Notification System với Message Broker

**Scenario:** Gửi notification khi user đặt hàng

**Không có Message Broker:**
```typescript
// ❌ Vấn đề:
async function createOrder(orderData: any) {
  const order = await Order.create(orderData);
  
  // Blocking - phải đợi từng bước
  await sendInAppNotification(order.userId, 'Order created'); // 200ms
  await sendEmail(order.userId, 'Order confirmation'); // 500ms
  await sendSMS(order.userId, 'Order #123 created'); // 300ms
  
  // Tổng: 1000ms - User phải đợi 1 giây!
  return order;
}
```

**Có Message Broker (Redis + Bull):**
```typescript
// ✅ Giải pháp:
import Queue from 'bull';

const notificationQueue = new Queue('notifications', {
  redis: { host: 'localhost', port: 6379 },
});

async function createOrder(orderData: any) {
  const order = await Order.create(orderData);
  
  // Non-blocking - thêm vào queue và return ngay
  await notificationQueue.add('order.created', {
    orderId: order.id,
    userId: order.userId,
    orderData: order,
  });
  
  return order; // Trả về ngay - 50ms
}

// Worker xử lý messages (chạy ở process khác)
notificationQueue.process('order.created', async (job) => {
  const { orderId, userId, orderData } = job.data;
  
  // Xử lý song song, không block main process
  await Promise.all([
    sendInAppNotification(userId, 'Order created'),
    sendEmail(userId, 'Order confirmation'),
    sendSMS(userId, `Order #${orderId} created`),
  ]);
});
```

**Kết quả:**
- User nhận response ngay (50ms thay vì 1000ms)
- Notifications được xử lý ở background
- Có thể retry nếu fail
- Có thể scale workers để xử lý nhiều hơn

#### So Sánh: Có vs Không Message Broker

| Tiêu chí | Không Message Broker | Có Message Broker |
|----------|---------------------|-------------------|
| **Response Time** | ⚠️ Chậm (phải đợi) | ✅ Nhanh (async) |
| **Reliability** | ⚠️ Nếu service down → fail | ✅ Messages được lưu, retry được |
| **Scalability** | ⚠️ Khó scale | ✅ Dễ scale (thêm workers) |
| **Decoupling** | ⚠️ Tight coupling | ✅ Loose coupling |
| **Complexity** | ✅ Đơn giản | ⚠️ Phức tạp hơn |

#### Khi Nào Nên Dùng Message Broker?

**✅ Nên dùng khi:**
- Cần xử lý bất đồng bộ (async)
- Có nhiều services cần giao tiếp
- Cần reliability (không mất messages)
- Cần scale (nhiều workers)
- Cần retry logic

**❌ Không cần khi:**
- Ứng dụng nhỏ, đơn giản
- Không cần async processing
- Real-time response là bắt buộc (nhưng có thể dùng WebSocket)

#### Message Broker trong Context của Novu

**Novu có cần Message Broker không?**

**Câu trả lời:** Tùy vào use case:

**1. Novu tự xử lý (Không cần broker):**
```typescript
// Novu đã có queue system riêng
await novu.trigger('workflow-id', {
  to: { subscriberId: 'user-123' },
  payload: { title: 'Hello' },
});
// Novu tự động queue và xử lý
```

**2. Cần Message Broker nếu:**
- Cần xử lý business logic trước khi gửi Novu
- Cần batch processing
- Cần integrate với nhiều systems
- Cần custom retry logic

**Ví dụ: Hybrid Approach**
```typescript
// Sử dụng Message Broker để xử lý business logic
// Sau đó mới gửi qua Novu

const notificationQueue = new Queue('notifications');

// Producer: Thêm vào queue
await notificationQueue.add('send-notification', {
  userId: 'user-123',
  event: 'order.created',
  orderData: order,
});

// Consumer: Xử lý và gửi qua Novu
notificationQueue.process('send-notification', async (job) => {
  const { userId, event, orderData } = job.data;
  
  // Business logic
  const user = await User.findById(userId);
  if (!user.isActive) return; // Skip inactive users
  
  // Custom processing
  const notificationContent = formatNotification(event, orderData);
  
  // Gửi qua Novu
  await novu.trigger('order-notification', {
    to: { subscriberId: userId },
    payload: notificationContent,
  });
});
```

### 3.5. Triển Khai Backend cho 3 Loại Thông Báo

Novu hỗ trợ 3 loại thông báo chính: **In-App**, **Web Push**, và **Mobile Push**. Dưới đây là cách triển khai backend cho từng loại.

#### 3.5.1. In-App Notifications (Thông Báo Trong Ứng Dụng)

**Đặc điểm:**
- Không cần setup credentials đặc biệt
- Tự động lưu trong inbox của Novu
- Hiển thị qua `<Inbox />` component trên frontend
- Không cần device tokens

#### 3.5.1.0. Workflow trong Novu - Có Bắt Buộc Phải Tạo Không?

**Câu hỏi thường gặp:** Khi gửi thông báo In-App, có cần phải tạo một workflow trên Novu dashboard không?

**Trả lời ngắn gọn:** **CÓ, BẮT BUỘC**. Bạn phải tạo workflow trước khi có thể trigger notification. Tuy nhiên, có 2 cách: tạo qua Dashboard hoặc tạo bằng Code (code-first).

##### A. Workflow là gì trong Novu?

**Workflow** (hay còn gọi là **Notification Template**) là một template định nghĩa:
- **Các bước (steps)** sẽ được thực hiện khi trigger
- **Channels** sẽ được sử dụng (In-App, Email, Push, SMS, etc.)
- **Template** cho nội dung notification
- **Logic** điều kiện, delay, digest, etc.

**Ví dụ Workflow:**
```
Workflow: "Order Confirmation"
├── Step 1: In-App Notification
│   └── Template: "Your order #{{orderNumber}} has been confirmed"
├── Step 2: Email
│   └── Template: "Thank you for your order..."
└── Step 3: Delay (24 hours)
    └── Step 4: Email Follow-up
        └── Template: "How was your order?"
```

##### B. Tại Sao Cần Workflow?

**1. Workflow định nghĩa cách notification được gửi:**
```typescript
// ❌ KHÔNG thể gửi trực tiếp mà không có workflow
await novu.sendInAppNotification(userId, 'Hello'); // ❌ Không có API này

// ✅ Phải trigger một workflow đã tạo sẵn
await novu.trigger('order-confirmation', { // 'order-confirmation' là workflow ID
  to: { subscriberId: userId },
  payload: { orderNumber: '123' },
});
```

**2. Workflow cho phép tái sử dụng:**
- Tạo 1 lần, dùng nhiều lần
- Có thể trigger từ nhiều nơi khác nhau
- Dễ maintain và update

**3. Workflow hỗ trợ multi-channel:**
- 1 workflow có thể gửi qua nhiều channels
- Có thể conditional (chỉ gửi email nếu user chưa đọc In-App)

##### C. Cách Tạo Workflow

**Có 2 cách tạo workflow:**

**Cách 1: Tạo qua Dashboard (UI) - Khuyến nghị cho Junior/Middle Level**

**Bước 1: Vào Novu Dashboard**
1. Đăng nhập vào [https://web.novu.co](https://web.novu.co)
2. Vào **Workflows** → **Create Workflow**

**Bước 2: Cấu hình Workflow**
```
1. Tên workflow: "in-app-notification" (hoặc tên khác)
2. Identifier: "in-app-notification" (dùng để trigger trong code)
3. Thêm Step: Chọn "In-App"
4. Cấu hình template:
   - Title: "{{title}}" hoặc "New Notification"
   - Body: "{{body}}"
5. Lưu workflow
```

**Bước 3: Sử dụng trong Code**
```typescript
// Trigger workflow đã tạo
await novu.trigger('in-app-notification', {
  to: { subscriberId: 'user-123' },
  payload: {
    title: 'Hello',
    body: 'You have a new message',
  },
});
```

**Cách 2: Tạo bằng Code (Code-First) - Khuyến nghị cho Senior/Principal Level**

Novu hỗ trợ tạo workflow bằng API, nhưng **vẫn cần tạo workflow trước**:

```typescript
// backend/services/workflow-setup.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

/**
 * Tạo workflow bằng code (chạy 1 lần khi setup)
 * Sau đó có thể trigger workflow này
 */
export async function setupInAppWorkflow() {
  try {
    // Kiểm tra workflow đã tồn tại chưa
    const workflows = await novu.workflows.list();
    const existing = workflows.data.find(
      (w: any) => w.identifier === 'in-app-notification'
    );

    if (existing) {
      console.log('Workflow already exists');
      return existing;
    }

    // Tạo workflow mới
    const workflow = await novu.workflows.create({
      name: 'In-App Notification',
      identifier: 'in-app-notification',
      description: 'Simple in-app notification workflow',
      steps: [
        {
          type: 'in-app',
          content: {
            title: '{{title}}',
            body: '{{body}}',
          },
        },
      ],
    });

    console.log('Workflow created:', workflow);
    return workflow;
  } catch (error) {
    console.error('Error creating workflow:', error);
    throw error;
  }
}

// Chạy khi app khởi động (migration script hoặc startup)
// await setupInAppWorkflow();
```

**Lưu ý:** Code-first workflow creation **vẫn cần workflow được tạo trước khi trigger**. Bạn không thể trigger một workflow chưa tồn tại.

##### D. So Sánh: Dashboard vs Code-First

| Tiêu chí | Dashboard (UI) | Code-First (API) |
|----------|---------------|------------------|
| **Dễ dùng** | ✅ Rất dễ | ⚠️ Cần code |
| **Visual** | ✅ Có UI trực quan | ❌ Không có UI |
| **Version Control** | ⚠️ Khó track changes | ✅ Có thể commit vào Git |
| **CI/CD** | ⚠️ Manual | ✅ Tự động hóa được |
| **Use case** | Junior/Middle | Senior/Principal |

##### E. Ví Dụ Hoàn Chỉnh: Tạo và Sử Dụng Workflow

**Bước 1: Tạo Workflow qua Dashboard**

1. Vào **Workflows** → **Create Workflow**
2. Đặt tên: `"user-notification"`
3. Identifier: `"user-notification"` (quan trọng - dùng trong code)
4. Thêm Step:
   - Type: **In-App**
   - Title: `"{{title}}"`
   - Body: `"{{body}}"`
   - Data: `"{{data}}"` (optional)
5. **Save** workflow

**Bước 2: Sử dụng trong Backend**

```typescript
// backend/services/notification.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class NotificationService {
  /**
   * Gửi In-App notification
   * Workflow "user-notification" phải đã được tạo trong dashboard
   */
  async sendInAppNotification(
    userId: string,
    title: string,
    body: string,
    data?: Record<string, any>
  ) {
    return await novu.trigger('user-notification', { // ← Workflow identifier
      to: {
        subscriberId: userId,
      },
      payload: {
        title,      // → {{title}} trong template
        body,       // → {{body}} trong template
        data,       // → {{data}} trong template (optional)
      },
    });
  }
}

// Sử dụng
const notificationService = new NotificationService();
await notificationService.sendInAppNotification(
  'user-123',
  'New Message',
  'You have a new message from John',
  { messageId: 'msg-456' }
);
```

**Bước 3: Frontend Hiển Thị**

```typescript
// Frontend: React
import { NovuProvider, Inbox } from '@novu/react';

function App() {
  return (
    <NovuProvider
      applicationIdentifier={process.env.NEXT_PUBLIC_NOVU_APP_ID!}
      subscriberId="user-123"
      subscriberHash="user-hash-from-backend"
    >
      <Inbox /> {/* Tự động hiển thị notifications từ workflow */}
    </NovuProvider>
  );
}
```

##### F. Lỗi Thường Gặp

**Lỗi 1: Workflow không tồn tại**
```typescript
// ❌ Lỗi: Workflow "non-existent-workflow" không tồn tại
await novu.trigger('non-existent-workflow', {
  to: { subscriberId: 'user-123' },
  payload: {},
});
// Error: Workflow with identifier "non-existent-workflow" not found
```

**Giải pháp:** Tạo workflow trước trong dashboard hoặc bằng code.

**Lỗi 2: Workflow không có In-App step**
```typescript
// ❌ Workflow "email-only" chỉ có Email step, không có In-App
await novu.trigger('email-only', {
  to: { subscriberId: 'user-123' },
  payload: {},
});
// Notification sẽ chỉ gửi email, không có In-App
```

**Giải pháp:** Đảm bảo workflow có step "In-App" được cấu hình.

**Lỗi 3: Payload không khớp với template**
```typescript
// ❌ Template yêu cầu {{title}} nhưng payload không có
await novu.trigger('user-notification', {
  to: { subscriberId: 'user-123' },
  payload: {
    body: 'Hello', // Thiếu 'title'
  },
});
// In-App sẽ hiển thị: Title = "", Body = "Hello"
```

**Giải pháp:** Đảm bảo payload có đủ các fields mà template cần.

##### G. Best Practices

**1. Naming Convention:**
```typescript
// ✅ Tốt: Tên rõ ràng, có prefix
'in-app-user-notification'
'email-order-confirmation'
'push-payment-reminder'

// ❌ Không tốt: Tên mơ hồ
'notification-1'
'workflow'
'test'
```

**2. Tạo Workflow cho từng Use Case:**
```typescript
// ✅ Tốt: Mỗi use case một workflow
'in-app-message-received'
'in-app-order-status-update'
'in-app-payment-reminder'

// ❌ Không tốt: Dùng chung 1 workflow cho tất cả
'in-app-notification' // Quá generic
```

**3. Version Control:**
- Document workflow identifier trong code comments
- Tạo migration script để setup workflows
- Track workflow changes trong Git (nếu dùng code-first)

**4. Testing:**
```typescript
// Test workflow trước khi deploy
async function testWorkflow() {
  try {
    await novu.trigger('user-notification', {
      to: { subscriberId: 'test-user' },
      payload: {
        title: 'Test',
        body: 'This is a test notification',
      },
    });
    console.log('✅ Workflow test passed');
  } catch (error) {
    console.error('❌ Workflow test failed:', error);
  }
}
```

##### H. Kết Luận

**Trả lời trực tiếp:**
- ✅ **CÓ, BẮT BUỘC** phải tạo workflow trước khi trigger In-App notification
- ✅ Có thể tạo qua **Dashboard** (dễ) hoặc bằng **Code** (linh hoạt)
- ✅ Workflow phải có **In-App step** để gửi In-App notification
- ✅ Workflow chỉ cần tạo **1 lần**, sau đó có thể trigger nhiều lần

**Workflow Flow:**
```
1. Tạo Workflow (Dashboard hoặc Code) → Lưu trong Novu
2. Trigger Workflow từ Backend → Novu xử lý
3. Frontend fetch notifications → Hiển thị trong Inbox
```

**Quick Start:**
1. Tạo workflow trong Dashboard với In-App step
2. Lấy workflow identifier
3. Trigger từ code với identifier đó
4. Frontend tự động hiển thị qua `<Inbox />`

**Cách triển khai:**

```typescript
// backend/services/in-app-notification.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class InAppNotificationService {
  /**
   * Gửi In-App notification đơn giản
   * Workflow phải có step "In-App" được cấu hình trong dashboard
   */
  async sendInAppNotification(
    subscriberId: string,
    workflowId: string,
    payload: {
      title?: string;
      body: string;
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title || 'Notification',
        body: payload.body,
        ...payload.data,
      },
    });
  }

  /**
   * Gửi In-App notification với custom data object
   * Data object cho phép filter và group notifications trong inbox
   */
  async sendInAppWithData(
    subscriberId: string,
    workflowId: string,
    data: {
      type: 'info' | 'warning' | 'error' | 'success';
      category: string;
      priority: 'low' | 'medium' | 'high';
      [key: string]: any;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...data,
      },
    });
  }
}

// Sử dụng
const inAppService = new InAppNotificationService();

// Gửi thông báo đơn giản
await inAppService.sendInAppNotification(
  'user-123',
  'new-message',
  {
    body: 'You have a new message from John',
    data: {
      messageId: 'msg-456',
      senderId: 'user-789',
    },
  }
);
```

**Lưu ý:**
- In-App notifications được lưu tự động trong Novu database
- Không cần lưu trữ device tokens
- Frontend sẽ fetch notifications qua `<Inbox />` component

#### 3.5.1.1. In-App Notifications và Mô Hình Pub-Sub

**Câu hỏi thường gặp:** Khi gửi thông báo In-App, có cần tuân thủ mô hình pub-sub không?

**Trả lời ngắn gọn:** **KHÔNG BẮT BUỘC**. Novu đã xử lý việc này tự động, nhưng bạn có thể implement pub-sub nếu muốn có kiến trúc tùy chỉnh.

**Giải thích chi tiết:**

##### A. Cách Novu Xử Lý In-App Notifications (Mặc Định)

Novu sử dụng **Request-Response pattern** kết hợp với **Polling/WebSocket**:

```typescript
// Backend: Gửi notification
await novu.trigger('workflow-id', {
  to: { subscriberId: 'user-123' },
  payload: { title: 'Hello', body: 'World' },
});

// Novu tự động:
// 1. Lưu notification vào database
// 2. Frontend polling hoặc WebSocket sẽ nhận được notification
```

**Frontend (Novu SDK tự động xử lý):**

```typescript
// @novu/react tự động polling hoặc WebSocket
<Inbox /> // Component này tự động fetch notifications
```

**Ưu điểm:**
- ✅ Đơn giản, không cần setup thêm
- ✅ Novu xử lý real-time updates tự động
- ✅ Không cần implement pub-sub riêng

**Nhược điểm:**
- ⚠️ Phụ thuộc vào Novu infrastructure
- ⚠️ Khó customize real-time behavior
- ⚠️ Không thể tách biệt hoàn toàn với Novu

##### B. Khi Nào Cần Pub-Sub Pattern?

**Cần pub-sub khi:**

1. **Multi-tenant với isolation cao:**
   - Mỗi tenant có message broker riêng
   - Cần kiểm soát hoàn toàn message flow

2. **Custom real-time requirements:**
   - Cần WebSocket riêng (không dùng Novu)
   - Cần custom message routing
   - Cần integrate với hệ thống messaging hiện có

3. **Event-driven architecture:**
   - Notification là một phần của event system lớn hơn
   - Cần event sourcing hoặc CQRS pattern

4. **Performance và scale:**
   - Cần xử lý hàng triệu notifications/second
   - Cần distributed message queue (Kafka, RabbitMQ)

##### C. Triển Khai Pub-Sub Pattern (Optional - Advanced)

Nếu bạn muốn implement pub-sub pattern, đây là cách:

```typescript
// backend/services/pub-sub-notification.service.ts
import { EventEmitter } from 'events';
import { Novu } from '@novu/api';
import { Redis } from 'ioredis';

// Option 1: EventEmitter (Simple, Single Process)
class NotificationEventEmitter extends EventEmitter {}
export const notificationEvents = new NotificationEventEmitter();

// Publisher: Gửi notification
export async function publishInAppNotification(
  subscriberId: string,
  notification: {
    title: string;
    body: string;
    data?: Record<string, any>;
  }
) {
  // 1. Lưu vào Novu (hoặc database riêng)
  const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
  await novu.trigger('in-app-workflow', {
    to: { subscriberId },
    payload: notification,
  });

  // 2. Publish event cho subscribers khác (nếu cần)
  notificationEvents.emit('in-app:notification', {
    subscriberId,
    notification,
    timestamp: Date.now(),
  });
}

// Subscriber: Lắng nghe notifications
notificationEvents.on('in-app:notification', async (data) => {
  // Xử lý notification (ví dụ: log, analytics, etc.)
  console.log('Notification published:', data);
});

// Option 2: Redis Pub-Sub (Distributed, Multi-Process)
const redis = new Redis(process.env.REDIS_URL);

// Publisher
export async function publishInAppNotificationRedis(
  subscriberId: string,
  notification: any
) {
  // 1. Lưu vào Novu
  const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
  await novu.trigger('in-app-workflow', {
    to: { subscriberId },
    payload: notification,
  });

  // 2. Publish vào Redis channel
  await redis.publish(
    `notifications:in-app:${subscriberId}`,
    JSON.stringify({
      subscriberId,
      notification,
      timestamp: Date.now(),
    })
  );
}

// Subscriber (trong process khác hoặc service khác)
redis.subscribe('notifications:in-app:*', (err, count) => {
  if (err) console.error('Subscribe error:', err);
  console.log(`Subscribed to ${count} channels`);
});

redis.on('message', (channel, message) => {
  const data = JSON.parse(message);
  console.log('Received notification:', data);
  // Xử lý notification (ví dụ: forward to WebSocket, analytics, etc.)
});

// Option 3: Kafka (Enterprise, High Throughput)
import { Kafka } from 'kafkajs';

const kafka = new Kafka({
  clientId: 'notification-service',
  brokers: process.env.KAFKA_BROKERS!.split(','),
});

const producer = kafka.producer();
const consumer = kafka.consumer({ groupId: 'notification-workers' });

// Publisher
export async function publishInAppNotificationKafka(
  subscriberId: string,
  notification: any
) {
  // 1. Lưu vào Novu
  const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
  await novu.trigger('in-app-workflow', {
    to: { subscriberId },
    payload: notification,
  });

  // 2. Publish vào Kafka topic
  await producer.send({
    topic: 'notifications-in-app',
    messages: [{
      key: subscriberId,
      value: JSON.stringify({
        subscriberId,
        notification,
        timestamp: Date.now(),
      }),
    }],
  });
}

// Consumer
await consumer.subscribe({ topic: 'notifications-in-app' });
await consumer.run({
  eachMessage: async ({ topic, partition, message }) => {
    const data = JSON.parse(message.value!.toString());
    // Xử lý notification (ví dụ: forward to WebSocket, analytics, etc.)
    console.log('Processing notification:', data);
  },
});
```

##### D. So Sánh: Novu Default vs Pub-Sub Pattern

| Tiêu chí | Novu Default | Pub-Sub Pattern |
|----------|-------------|-----------------|
| **Độ phức tạp** | ⭐ Đơn giản | ⭐⭐⭐ Phức tạp |
| **Setup** | Không cần | Cần message broker |
| **Real-time** | ✅ Tự động | ✅ Tùy chỉnh |
| **Scale** | Phụ thuộc Novu | Tự kiểm soát |
| **Cost** | Phụ thuộc Novu plan | Infrastructure riêng |
| **Flexibility** | ⚠️ Giới hạn | ✅ Hoàn toàn linh hoạt |
| **Use case** | Hầu hết apps | Enterprise, custom requirements |

##### E. Khuyến Nghị

**Junior/Middle Level:**
- ✅ **Dùng Novu default** - Đơn giản, đủ dùng cho hầu hết trường hợp
- ❌ Không cần pub-sub pattern

**Senior Level:**
- ✅ **Dùng Novu default** cho In-App notifications
- ✅ **Cân nhắc pub-sub** nếu:
  - Cần integrate với event system hiện có
  - Cần custom real-time behavior
  - Cần analytics/processing riêng

**Principal Level:**
- ✅ **Hybrid approach:**
  - Novu cho notification delivery
  - Pub-sub cho event processing, analytics, integration
- ✅ **Kafka/RabbitMQ** cho high-throughput scenarios
- ✅ **Event sourcing** nếu cần audit trail

##### F. Kết Luận

**Trả lời trực tiếp:** 
- **KHÔNG BẮT BUỘC** tuân thủ pub-sub pattern khi dùng Novu In-App notifications
- Novu đã xử lý real-time updates tự động
- Chỉ implement pub-sub nếu có yêu cầu đặc biệt về architecture, scale, hoặc integration

**Best Practice:**
- Bắt đầu với Novu default
- Chỉ thêm pub-sub khi thực sự cần thiết
- Sử dụng pub-sub cho event processing, không thay thế Novu

#### 3.5.2. Web Push Notifications (Thông Báo Đẩy Web)

**Đặc điểm:**
- Sử dụng Web Push API và Service Workers
- Cần setup FCM (Firebase Cloud Messaging) integration
- Cần lưu device tokens từ frontend
- Hoạt động khi browser đang chạy (không cần tab mở)
- Yêu cầu HTTPS

**Setup FCM Integration trong Novu Dashboard:**

1. Vào **Integrations** → **Push** → **FCM**
2. Upload **Service Account Key JSON** từ Firebase Console
3. Lấy **Integration Identifier** (ví dụ: `fcm-abc123`)

**Cách triển khai Backend:**

```typescript
// backend/services/web-push-notification.service.ts
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class WebPushNotificationService {
  /**
   * Lưu Web Push device token cho subscriber
   * Frontend sẽ gửi subscription object từ Service Worker
   */
  async saveWebPushToken(
    subscriberId: string,
    subscription: {
      endpoint: string;
      keys: {
        p256dh: string;
        auth: string;
      };
    },
    integrationIdentifier: string
  ) {
    // Extract device token từ subscription endpoint
    // FCM endpoint format: https://fcm.googleapis.com/fcm/send/{token}
    const deviceToken = subscription.endpoint.split('/').pop() || subscription.endpoint;

    return await novu.subscribers.credentials.update(
      {
        providerId: ChatOrPushProviderEnum.Fcm,
        credentials: {
          deviceTokens: [deviceToken],
        },
        integrationIdentifier,
      },
      subscriberId
    );
  }

  /**
   * Gửi Web Push notification
   * Workflow phải có step "Push" được cấu hình
   */
  async sendWebPush(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      icon?: string;
      badge?: string;
      url?: string;
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        icon: payload.icon,
        badge: payload.badge,
        url: payload.url,
        ...payload.data,
      },
    });
  }

  /**
   * Gửi Web Push với custom link (deep link)
   */
  async sendWebPushWithLink(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      link: string; // Relative URL như "/messages/123"
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
      },
      overrides: {
        providers: {
          fcm: {
            webPush: {
              fcmOptions: {
                link: payload.link, // Relative link
              },
            },
          },
        },
      },
    });
  }
}

// Sử dụng
const webPushService = new WebPushNotificationService();

// 1. Lưu device token khi user subscribe
// Frontend gửi subscription object lên backend
app.post('/api/push/subscribe', async (req, res) => {
  const { subscriberId, subscription } = req.body;
  
  await webPushService.saveWebPushToken(
    subscriberId,
    subscription,
    process.env.FCM_INTEGRATION_ID! // Lấy từ dashboard
  );
  
  res.json({ success: true });
});

// 2. Gửi web push notification
await webPushService.sendWebPush(
  'user-123',
  'web-push-notification',
  {
    title: 'New Message',
    body: 'You have a new message',
    icon: '/icon-192x192.png',
    badge: '/badge-72x72.png',
    url: '/messages',
    data: {
      messageId: 'msg-456',
    },
  }
);
```

**Frontend Setup (cho reference):**

```typescript
// Frontend: Đăng ký Service Worker và lấy subscription
async function subscribeToWebPush() {
  // 1. Đăng ký Service Worker
  const registration = await navigator.serviceWorker.register('/sw.js');
  
  // 2. Yêu cầu permission
  const permission = await Notification.requestPermission();
  if (permission !== 'granted') {
    throw new Error('Permission denied');
  }
  
  // 3. Subscribe push
  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: VAPID_PUBLIC_KEY, // Từ Firebase
  });
  
  // 4. Gửi subscription lên backend
  await fetch('/api/push/subscribe', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      subscriberId: userId,
      subscription: subscription.toJSON(),
    }),
  });
}
```

#### 3.5.3. Mobile Push Notifications (Thông Báo Đẩy Mobile)

**Đặc điểm:**
- **Android**: Sử dụng FCM (Firebase Cloud Messaging)
- **iOS**: Sử dụng APNs (Apple Push Notification service)
- Cần lưu device tokens từ mobile app
- Hoạt động khi app đóng hoặc ở background
- Cần setup credentials cho từng platform

**Setup trong Novu Dashboard:**

**Cho Android (FCM):**
1. Vào **Integrations** → **Push** → **FCM**
2. Upload **Service Account Key JSON** từ Firebase Console
3. Lấy **Integration Identifier**

**Cho iOS (APNs):**
1. Vào **Integrations** → **Push** → **APNs**
2. Upload **APNs Key (.p8)** hoặc **APNs Certificate (.p12)**
3. Nhập **Key ID**, **Team ID**, **Bundle ID**
4. Lấy **Integration Identifier**

**Cách triển khai Backend:**

```typescript
// backend/services/mobile-push-notification.service.ts
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class MobilePushNotificationService {
  /**
   * Lưu FCM device token cho Android
   */
  async saveFCMToken(
    subscriberId: string,
    deviceToken: string,
    integrationIdentifier: string
  ) {
    return await novu.subscribers.credentials.update(
      {
        providerId: ChatOrPushProviderEnum.Fcm,
        credentials: {
          deviceTokens: [deviceToken],
        },
        integrationIdentifier,
      },
      subscriberId
    );
  }

  /**
   * Lưu APNs device token cho iOS
   */
  async saveAPNsToken(
    subscriberId: string,
    deviceToken: string,
    integrationIdentifier: string
  ) {
    return await novu.subscribers.credentials.update(
      {
        providerId: ChatOrPushProviderEnum.Apns,
        credentials: {
          deviceTokens: [deviceToken],
        },
        integrationIdentifier,
      },
      subscriberId
    );
  }

  /**
   * Gửi push notification cho Android (FCM)
   */
  async sendAndroidPush(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      data?: Record<string, any>;
      imageUrl?: string;
      sound?: string;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        ...payload.data,
      },
      overrides: {
        providers: {
          fcm: {
            notification: {
              title: payload.title,
              body: payload.body,
              imageUrl: payload.imageUrl,
              sound: payload.sound || 'default',
            },
            android: {
              notification: {
                sound: payload.sound || 'default',
                channelId: 'default', // Android notification channel
              },
            },
          },
        },
      },
    });
  }

  /**
   * Gửi push notification cho iOS (APNs)
   */
  async sendIOSPush(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      data?: Record<string, any>;
      sound?: string;
      badge?: number;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        ...payload.data,
      },
      overrides: {
        apns: {
          payload: {
            aps: {
              alert: {
                title: payload.title,
                body: payload.body,
              },
              sound: payload.sound || 'default',
              badge: payload.badge,
            },
            ...payload.data,
          },
        },
      },
    });
  }

  /**
   * Gửi push notification cho cả Android và iOS
   * Novu tự động detect platform dựa trên device token
   */
  async sendMobilePush(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      data?: Record<string, any>;
      imageUrl?: string;
      sound?: string;
      badge?: number;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        imageUrl: payload.imageUrl,
        sound: payload.sound,
        badge: payload.badge,
        ...payload.data,
      },
      overrides: {
        providers: {
          fcm: {
            notification: {
              title: payload.title,
              body: payload.body,
              imageUrl: payload.imageUrl,
              sound: payload.sound || 'default',
            },
            android: {
              notification: {
                sound: payload.sound || 'default',
                channelId: 'default',
              },
            },
          },
        },
        apns: {
          payload: {
            aps: {
              alert: {
                title: payload.title,
                body: payload.body,
              },
              sound: payload.sound || 'default',
              badge: payload.badge,
            },
            ...payload.data,
          },
        },
      },
    });
  }

  /**
   * Gửi push notification với device tokens trực tiếp (just-in-time)
   * Không cần lưu tokens trước, hữu ích cho one-time notifications
   */
  async sendPushWithTokens(
    subscriberId: string,
    workflowId: string,
    deviceTokens: string[],
    providerId: ChatOrPushProviderEnum.Fcm | ChatOrPushProviderEnum.Apns,
    integrationIdentifier: string,
    payload: {
      title: string;
      body: string;
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
        channels: [
          {
            providerId,
            credentials: {
              deviceTokens,
            },
            integrationIdentifier,
          },
        ],
      },
      payload: {
        title: payload.title,
        body: payload.body,
        ...payload.data,
      },
    });
  }
}

// Sử dụng
const mobilePushService = new MobilePushNotificationService();

// 1. Lưu device token từ mobile app
app.post('/api/mobile/push/token', async (req, res) => {
  const { subscriberId, deviceToken, platform } = req.body;
  
  if (platform === 'android') {
    await mobilePushService.saveFCMToken(
      subscriberId,
      deviceToken,
      process.env.FCM_INTEGRATION_ID!
    );
  } else if (platform === 'ios') {
    await mobilePushService.saveAPNsToken(
      subscriberId,
      deviceToken,
      process.env.APNS_INTEGRATION_ID!
    );
  }
  
  res.json({ success: true });
});

// 2. Gửi push notification
await mobilePushService.sendMobilePush(
  'user-123',
  'mobile-push-notification',
  {
    title: 'New Order',
    body: 'Your order #12345 has been shipped',
    imageUrl: 'https://example.com/shipping-icon.png',
    sound: 'notification.wav',
    badge: 1,
    data: {
      orderId: '12345',
      type: 'order_update',
    },
  }
);
```

#### 3.5.4. So Sánh và Khi Nào Dùng Loại Nào

| Tiêu chí | In-App | Web Push | Mobile Push |
|----------|--------|----------|-------------|
| **Setup phức tạp** | ⭐ Dễ nhất | ⭐⭐ Trung bình | ⭐⭐⭐ Phức tạp nhất |
| **Cần credentials** | ❌ Không | ✅ FCM | ✅ FCM/APNs |
| **Cần device tokens** | ❌ Không | ✅ Có | ✅ Có |
| **Hoạt động khi app đóng** | ❌ Không | ✅ Có (browser chạy) | ✅ Có |
| **Lưu trữ** | ✅ Tự động trong Novu | ⚠️ Cần lưu tokens | ⚠️ Cần lưu tokens |
| **Use case** | Thông báo trong app, có thể xem lại | Re-engagement web, alerts | Mobile app notifications |

**Khuyến nghị:**
- **In-App**: Dùng cho tất cả thông báo thông thường, luôn bật
- **Web Push**: Dùng khi cần reach user ngay cả khi tab đóng
- **Mobile Push**: Dùng cho mobile apps, thông báo khẩn cấp

#### 3.5.5. Workflow Kết Hợp Cả 3 Loại

```typescript
// backend/services/unified-notification.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class UnifiedNotificationService {
  /**
   * Gửi notification qua tất cả channels có sẵn
   * Workflow phải có cả 3 steps: In-App, Push (Web), Push (Mobile)
   */
  async sendMultiChannelNotification(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      priority: 'low' | 'medium' | 'high';
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        priority: payload.priority,
        ...payload.data,
      },
      // Novu tự động gửi qua tất cả channels được enable
      // trong workflow và subscriber preferences
    });
  }

  /**
   * Gửi notification với fallback strategy
   * 1. In-App (luôn gửi)
   * 2. Web Push (nếu có token)
   * 3. Mobile Push (nếu có token)
   * 4. Email (fallback nếu push fail)
   */
  async sendWithFallback(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      email?: string;
    }
  ) {
    // Workflow structure:
    // Step 1: In-App (always)
    // Step 2: Push (conditional - nếu có token)
    // Step 3: Email (fallback)
    
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
        email: payload.email,
      },
      payload: {
        title: payload.title,
        body: payload.body,
      },
    });
  }
}
```

### 4. Tạo Workflow Đầu Tiên

#### 4.1. Trong Novu Dashboard

1. Vào **Workflows** → **Create Workflow**
2. Đặt tên: `welcome-email`
3. Thêm step **Email**
4. Thiết kế template:
   ```
   Subject: Welcome {{name}}!
   Body: Hi {{name}}, welcome to our platform!
   ```
5. Lưu và kích hoạt workflow

#### 4.2. Sử Dụng Workflow

```typescript
// Gửi thông báo khi user đăng ký
async function onUserSignup(user: User) {
  await novu.trigger('welcome-email', {
    to: {
      subscriberId: user.id,
      email: user.email,
      firstName: user.firstName,
    },
    payload: {
      name: user.firstName,
    },
  });
}
```

### 5. Hiển Thị Thông Báo In-App

```typescript
// components/NotificationBell.tsx
import { useNotifications } from '@novu/react';

function NotificationBell() {
  const { notifications, unreadCount } = useNotifications();
  
  return (
    <div>
      <button>
        🔔 Notifications
        {unreadCount > 0 && (
          <span className="badge">{unreadCount}</span>
        )}
      </button>
    </div>
  );
}
```

**Giải thích:**
- `useNotifications()`: Hook cung cấp danh sách thông báo và số lượng chưa đọc
- `notifications`: Mảng các thông báo
- `unreadCount`: Số thông báo chưa đọc

### 6. Tóm Tắt: 3 Loại Thông Báo trong Novu

#### Bảng So Sánh Nhanh

| Loại | Setup Backend | Cần Credentials | Cần Device Tokens | Hoạt Động Khi App Đóng |
|------|---------------|-----------------|-------------------|------------------------|
| **In-App** | ✅ Đơn giản nhất | ❌ Không | ❌ Không | ❌ Không |
| **Web Push** | ⚠️ Trung bình | ✅ FCM | ✅ Có | ✅ Có (browser chạy) |
| **Mobile Push** | ⚠️ Phức tạp | ✅ FCM/APNs | ✅ Có | ✅ Có |

#### Quick Start Code

```typescript
// 1. In-App (Không cần setup gì thêm)
await novu.trigger('workflow-id', {
  to: { subscriberId: 'user-123' },
  payload: { body: 'Hello' },
});

// 2. Web Push (Cần lưu device token trước)
await novu.subscribers.credentials.update(
  {
    providerId: ChatOrPushProviderEnum.Fcm,
    credentials: { deviceTokens: ['token'] },
    integrationIdentifier: 'fcm-123',
  },
  'user-123'
);
await novu.trigger('workflow-id', {
  to: { subscriberId: 'user-123' },
  payload: { title: 'Hello', body: 'World' },
});

// 3. Mobile Push (Cần lưu device token trước)
await novu.subscribers.credentials.update(
  {
    providerId: ChatOrPushProviderEnum.Fcm, // Android
    // hoặc ChatOrPushProviderEnum.Apns, // iOS
    credentials: { deviceTokens: ['token'] },
    integrationIdentifier: 'fcm-123',
  },
  'user-123'
);
await novu.trigger('workflow-id', {
  to: { subscriberId: 'user-123' },
  payload: { title: 'Hello', body: 'World' },
});
```

---

## Middle Level

### 1. Workflows Nâng Cao

#### 1.1. Workflow với Nhiều Steps

```typescript
// backend/services/notification.service.ts
import novu from './novu.service';

async function sendOrderConfirmation(orderId: string) {
  await novu.trigger('order-confirmation', {
    to: {
      subscriberId: order.userId,
    },
    payload: {
      orderNumber: orderId,
      items: order.items,
      total: order.total,
      shippingAddress: order.shippingAddress,
    },
  });
}
```

**Workflow Structure trong Dashboard:**
1. **In-App Step**: Hiển thị thông báo ngay lập tức
2. **Email Step**: Gửi email xác nhận
3. **Delay Step**: Chờ 24 giờ
4. **Email Step**: Gửi email follow-up

#### 1.2. Conditional Steps

```typescript
// Workflow với điều kiện
async function sendNotificationBasedOnUserType(user: User) {
  await novu.trigger('user-notification', {
    to: {
      subscriberId: user.id,
    },
    payload: {
      userType: user.type, // 'premium' hoặc 'free'
      name: user.name,
    },
  });
}
```

**Trong Dashboard:**
- Thêm **Filter** step
- Điều kiện: `{{userType}} === 'premium'`
- Nếu true → gửi email premium
- Nếu false → gửi email free

#### 1.3. Digest (Batching) Notifications

```typescript
// Gửi thông báo tổng hợp hàng ngày
async function sendDailyDigest(userId: string) {
  await novu.trigger('daily-digest', {
    to: {
      subscriberId: userId,
    },
    payload: {
      date: new Date().toISOString(),
    },
  });
}
```

**Cấu hình Digest trong Dashboard:**
- Chọn **Digest** step
- Type: **Regular** (duration-based)
- Duration: `1 day`
- Tất cả thông báo trong 24h sẽ được gộp thành 1 email

### 2. Customization Inbox Component

#### 2.1. Custom Styling

```typescript
// App.tsx
import { Inbox } from '@novu/react';

function App() {
  return (
    <Inbox
      styles={{
        root: {
          width: '400px',
          height: '600px',
        },
        header: {
          backgroundColor: '#1a1a1a',
          color: '#ffffff',
        },
        notificationItem: {
          padding: '16px',
          borderBottom: '1px solid #e0e0e0',
        },
      }}
    />
  );
}
```

#### 2.2. Custom Render Props

```typescript
import { Inbox } from '@novu/react';

function CustomInbox() {
  return (
    <Inbox
      renderNotification={(notification) => (
        <div className="custom-notification">
          <h3>{notification.template.name}</h3>
          <p>{notification.content}</p>
          <span>{new Date(notification.createdAt).toLocaleString()}</span>
        </div>
      )}
      renderEmpty={() => (
        <div className="empty-state">
          <p>No notifications yet</p>
        </div>
      )}
    />
  );
}
```

**Giải thích:**
- `renderNotification`: Custom cách hiển thị từng thông báo
- `renderEmpty`: Custom UI khi không có thông báo

### 3. Quản Lý Subscribers

#### 3.1. Cập Nhật Subscriber

```typescript
// backend/services/subscriber.service.ts
import novu from './novu.service';

async function updateSubscriber(
  subscriberId: string,
  data: {
    email?: string;
    phone?: string;
    firstName?: string;
    lastName?: string;
    avatar?: string;
  }
) {
  await novu.subscribers.update(subscriberId, {
    email: data.email,
    phone: data.phone,
    firstName: data.firstName,
    lastName: data.lastName,
    avatar: data.avatar,
  });
}
```

#### 3.2. Thêm Custom Data

```typescript
async function addSubscriberMetadata(
  subscriberId: string,
  metadata: Record<string, any>
) {
  await novu.subscribers.update(subscriberId, {
    data: metadata, // Custom data để filter/segment
  });
}

// Ví dụ
await addSubscriberMetadata('user-123', {
  plan: 'premium',
  company: 'Acme Corp',
  signupDate: '2024-01-15',
});
```

#### 3.3. Preferences Management

```typescript
// Cho phép user chọn kênh nhận thông báo
async function updateSubscriberPreferences(
  subscriberId: string,
  preferences: {
    email?: boolean;
    sms?: boolean;
    inApp?: boolean;
    push?: boolean;
  }
) {
  await novu.subscribers.updatePreferences(subscriberId, {
    channels: {
      email: preferences.email,
      sms: preferences.sms,
      inApp: preferences.inApp,
      push: preferences.push,
    },
  });
}
```

### 4. Topics (Nhóm Subscribers)

#### 4.1. Tạo Topic

```typescript
// backend/services/topic.service.ts
import novu from './novu.service';

async function createTopic(key: string, name: string) {
  await novu.topics.create({
    key, // 'admins', 'beta-users', etc.
    name, // 'Administrators', 'Beta Testers'
  });
}
```

#### 4.2. Thêm Subscribers vào Topic

```typescript
async function addSubscriberToTopic(
  topicKey: string,
  subscriberIds: string[]
) {
  await novu.topics.addSubscribers(topicKey, {
    subscribers: subscriberIds,
  });
}
```

#### 4.3. Gửi Thông Báo đến Topic

```typescript
async function notifyAdmins(message: string) {
  await novu.trigger('admin-alert', {
    to: [{ type: 'Topic', topicKey: 'admins' }],
    payload: {
      message,
      timestamp: new Date().toISOString(),
    },
  });
}
```

### 5. Error Handling và Retry Logic

```typescript
// backend/services/notification.service.ts
import novu from './novu.service';

async function sendNotificationWithRetry(
  workflowId: string,
  payload: any,
  maxRetries = 3
) {
  let attempts = 0;
  
  while (attempts < maxRetries) {
    try {
      const result = await novu.trigger(workflowId, payload);
      return result;
    } catch (error) {
      attempts++;
      
      if (attempts >= maxRetries) {
        // Log error to monitoring service
        console.error('Failed to send notification after retries:', error);
        throw error;
      }
      
      // Exponential backoff
      await new Promise(resolve => 
        setTimeout(resolve, Math.pow(2, attempts) * 1000)
      );
    }
  }
}
```

### 6. Triển Khai Nâng Cao cho 3 Loại Thông Báo (Middle Level)

#### 6.1. Conditional Notifications dựa trên Channel Availability

```typescript
// backend/services/smart-notification.service.ts
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class SmartNotificationService {
  /**
   * Gửi notification thông minh: tự động chọn channel tốt nhất
   * Priority: In-App > Web Push > Mobile Push > Email
   */
  async sendSmartNotification(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      priority: 'low' | 'medium' | 'high';
    }
  ) {
    // 1. Kiểm tra subscriber có device tokens không
    const subscriber = await novu.subscribers.get(subscriberId);
    const hasPushTokens = this.hasPushCredentials(subscriber);
    
    // 2. Workflow sẽ tự động chọn channel dựa trên availability
    // Cấu hình trong Dashboard: Enable tất cả channels
    // Novu sẽ tự động skip channels không có credentials
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        priority: payload.priority,
      },
    });
  }

  private hasPushCredentials(subscriber: any): boolean {
    return subscriber.channels?.some((ch: any) => 
      ch.providerId === ChatOrPushProviderEnum.Fcm || 
      ch.providerId === ChatOrPushProviderEnum.Apns
    ) || false;
  }

  /**
   * Gửi notification với fallback strategy
   * Thử In-App trước, nếu fail thì thử Push, cuối cùng là Email
   */
  async sendWithFallback(
    subscriberId: string,
    workflows: {
      inApp: string;
      push: string;
      email: string;
    },
    payload: any
  ) {
    try {
      // Thử In-App trước
      return await novu.trigger(workflows.inApp, {
        to: { subscriberId },
        payload,
      });
    } catch (error) {
      console.warn('In-App failed, trying Push:', error);
      
      try {
        // Thử Push
        return await novu.trigger(workflows.push, {
          to: { subscriberId },
          payload,
        });
      } catch (pushError) {
        console.warn('Push failed, falling back to Email:', pushError);
        
        // Fallback to Email
        return await novu.trigger(workflows.email, {
          to: { subscriberId },
          payload,
        });
      }
    }
  }
}
```

#### 6.2. Batch Processing cho Device Tokens

```typescript
// backend/services/batch-push.service.ts
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class BatchPushService {
  /**
   * Lưu nhiều device tokens cùng lúc (cho user có nhiều devices)
   */
  async saveMultipleTokens(
    subscriberId: string,
    tokens: {
      web?: string[];
      android?: string[];
      ios?: string[];
    },
    integrationIdentifiers: {
      fcm?: string;
      apns?: string;
    }
  ) {
    const updates = [];

    // Update FCM tokens (cho cả Web và Android)
    if (tokens.web?.length || tokens.android?.length) {
      const fcmTokens = [
        ...(tokens.web || []),
        ...(tokens.android || []),
      ];
      
      updates.push(
        novu.subscribers.credentials.update(
          {
            providerId: ChatOrPushProviderEnum.Fcm,
            credentials: {
              deviceTokens: fcmTokens,
            },
            integrationIdentifier: integrationIdentifiers.fcm!,
          },
          subscriberId
        )
      );
    }

    // Update APNs tokens (cho iOS)
    if (tokens.ios?.length) {
      updates.push(
        novu.subscribers.credentials.update(
          {
            providerId: ChatOrPushProviderEnum.Apns,
            credentials: {
              deviceTokens: tokens.ios,
            },
            integrationIdentifier: integrationIdentifiers.apns!,
          },
          subscriberId
        )
      );
    }

    await Promise.all(updates);
  }

  /**
   * Gửi push notification đến tất cả devices của user
   */
  async sendToAllDevices(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      data?: Record<string, any>;
    }
  ) {
    // Novu tự động gửi đến tất cả device tokens đã lưu
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        title: payload.title,
        body: payload.body,
        ...payload.data,
      },
    });
  }

  /**
   * Xóa device token cũ (khi user logout hoặc uninstall app)
   */
  async removeDeviceToken(
    subscriberId: string,
    tokenToRemove: string,
    providerId: ChatOrPushProviderEnum,
    integrationIdentifier: string
  ) {
    // Lấy tokens hiện tại
    const subscriber = await novu.subscribers.get(subscriberId);
    const channel = subscriber.channels?.find(
      (ch: any) => 
        ch.providerId === providerId && 
        ch.integrationIdentifier === integrationIdentifier
    );

    if (!channel) return;

    // Filter out token cần xóa
    const remainingTokens = channel.credentials.deviceTokens.filter(
      (token: string) => token !== tokenToRemove
    );

    // Update với tokens còn lại
    await novu.subscribers.credentials.update(
      {
        providerId,
        credentials: {
          deviceTokens: remainingTokens,
        },
        integrationIdentifier,
      },
      subscriberId
    );
  }
}
```

#### 6.3. Advanced In-App Notifications với Tabs và Filtering

```typescript
// backend/services/advanced-in-app.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class AdvancedInAppService {
  /**
   * Gửi In-App notification với data object để filter vào tabs
   * Frontend có thể group notifications theo category
   */
  async sendCategorizedNotification(
    subscriberId: string,
    workflowId: string,
    category: 'messages' | 'orders' | 'system' | 'promotions',
    payload: {
      title: string;
      body: string;
      [key: string]: any;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
        // Data object để filter trong Inbox tabs
        category,
        timestamp: new Date().toISOString(),
      },
    });
  }

  /**
   * Gửi In-App notification với severity level
   * Severity: info, warning, error, success
   */
  async sendWithSeverity(
    subscriberId: string,
    workflowId: string,
    severity: 'info' | 'warning' | 'error' | 'success',
    payload: {
      title: string;
      body: string;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
        severity, // Novu sẽ hiển thị với icon/color tương ứng
      },
    });
  }

  /**
   * Gửi In-App notification với action buttons
   * Actions sẽ hiển thị trong Inbox UI
   */
  async sendWithActions(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      actions: Array<{
        label: string;
        url: string;
        primary?: boolean;
      }>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
        // Actions sẽ được render trong Inbox component
      },
    });
  }
}
```

#### 6.4. Web Push với Custom Actions và Deep Links

```typescript
// backend/services/advanced-web-push.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class AdvancedWebPushService {
  /**
   * Gửi Web Push với custom action buttons
   * Actions sẽ hiển thị trong notification
   */
  async sendWithActions(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      icon?: string;
      badge?: string;
      actions: Array<{
        action: string; // ID của action
        title: string; // Label hiển thị
        icon?: string;
      }>;
      data: {
        url: string;
        [key: string]: any;
      };
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
      },
      overrides: {
        providers: {
          fcm: {
            webPush: {
              notification: {
                title: payload.title,
                body: payload.body,
                icon: payload.icon,
                badge: payload.badge,
                actions: payload.actions,
                data: payload.data,
              },
              fcmOptions: {
                link: payload.data.url,
              },
            },
          },
        },
      },
    });
  }

  /**
   * Gửi Web Push với image
   */
  async sendWithImage(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      imageUrl: string;
      url: string;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
      },
      overrides: {
        providers: {
          fcm: {
            webPush: {
              notification: {
                title: payload.title,
                body: payload.body,
                image: payload.imageUrl,
              },
              fcmOptions: {
                link: payload.url,
              },
            },
          },
        },
      },
    });
  }

  /**
   * Gửi Web Push với tag để replace notification cũ
   */
  async sendWithTag(
    subscriberId: string,
    workflowId: string,
    tag: string, // Unique tag để group/replace notifications
    payload: {
      title: string;
      body: string;
      url: string;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
        tag, // Notification cùng tag sẽ replace nhau
      },
      overrides: {
        providers: {
          fcm: {
            webPush: {
              notification: {
                title: payload.title,
                body: payload.body,
                tag, // Browser sẽ replace notification cũ cùng tag
              },
              fcmOptions: {
                link: payload.url,
              },
            },
          },
        },
      },
    });
  }
}
```

#### 6.5. Mobile Push với Rich Notifications và Categories

```typescript
// backend/services/advanced-mobile-push.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({
  secretKey: process.env.NOVU_SECRET_KEY!,
});

export class AdvancedMobilePushService {
  /**
   * Gửi Android Push với Big Picture (large image)
   */
  async sendAndroidBigPicture(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      imageUrl: string;
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
      },
      overrides: {
        providers: {
          fcm: {
            notification: {
              title: payload.title,
              body: payload.body,
              imageUrl: payload.imageUrl,
            },
            android: {
              notification: {
                style: 'bigpicture',
                bigPicture: payload.imageUrl,
                channelId: 'image_notifications',
              },
            },
          },
        },
      },
    });
  }

  /**
   * Gửi iOS Push với notification categories (action buttons)
   */
  async sendIOSWithCategory(
    subscriberId: string,
    workflowId: string,
    payload: {
      title: string;
      body: string;
      categoryId: string; // Notification category đã setup trong app
      data?: Record<string, any>;
    }
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: {
        ...payload,
      },
      overrides: {
        apns: {
          payload: {
            aps: {
              alert: {
                title: payload.title,
                body: payload.body,
              },
              category: payload.categoryId, // iOS notification category
              sound: 'default',
            },
            ...payload.data,
          },
        },
      },
    });
  }

  /**
   * Gửi Mobile Push với silent notification (data-only)
   * Không hiển thị notification, chỉ gửi data để app xử lý
   */
  async sendSilentPush(
    subscriberId: string,
    workflowId: string,
    data: Record<string, any>
  ) {
    return await novu.trigger(workflowId, {
      to: {
        subscriberId,
      },
      payload: data,
      overrides: {
        providers: {
          fcm: {
            type: 'data', // Data-only notification
            data,
          },
        },
        apns: {
          payload: {
            aps: {
              'content-available': 1, // Silent notification
            },
            ...data,
          },
        },
      },
    });
  }

  /**
   * Gửi Mobile Push với scheduled delivery
   * Sử dụng FCM scheduled messages hoặc delay trong workflow
   */
  async sendScheduledPush(
    subscriberId: string,
    workflowId: string,
    scheduleTime: Date,
    payload: {
      title: string;
      body: string;
    }
  ) {
    // Option 1: Sử dụng delay trong workflow
    // Workflow sẽ có delay step trước push step
    
    // Option 2: Schedule trong backend và trigger sau
    const delayMs = scheduleTime.getTime() - Date.now();
    
    if (delayMs > 0) {
      setTimeout(async () => {
        await novu.trigger(workflowId, {
          to: { subscriberId },
          payload,
        });
      }, delayMs);
    } else {
      // Gửi ngay nếu thời gian đã qua
      await novu.trigger(workflowId, {
        to: { subscriberId },
        payload,
      });
    }
  }
}
```

---

## Senior Level

### 1. Architecture Patterns

#### 1.1. Event-Driven Notification System

```typescript
// backend/events/notification.events.ts
import { EventEmitter } from 'events';

class NotificationEventEmitter extends EventEmitter {}

export const notificationEvents = new NotificationEventEmitter();

// Listeners
notificationEvents.on('user.registered', async (user) => {
  await sendWelcomeNotification(user);
});

notificationEvents.on('order.created', async (order) => {
  await sendOrderConfirmation(order);
});

notificationEvents.on('payment.completed', async (payment) => {
  await sendReceipt(payment);
});
```

#### 1.2. Notification Queue với Bull

```typescript
// backend/queues/notification.queue.ts
import Queue from 'bull';
import novu from '../services/novu.service';

const notificationQueue = new Queue('notifications', {
  redis: {
    host: process.env.REDIS_HOST,
    port: parseInt(process.env.REDIS_PORT || '6379'),
  },
});

// Process jobs
notificationQueue.process(async (job) => {
  const { workflowId, payload } = job.data;
  
  try {
    await novu.trigger(workflowId, payload);
  } catch (error) {
    // Retry logic
    throw error;
  }
});

// Add job to queue
export async function queueNotification(
  workflowId: string,
  payload: any,
  options?: { delay?: number; priority?: number }
) {
  await notificationQueue.add(
    { workflowId, payload },
    {
      delay: options?.delay,
      priority: options?.priority,
      attempts: 3,
      backoff: {
        type: 'exponential',
        delay: 2000,
      },
    }
  );
}
```

#### 1.3. Repository Pattern cho Notifications

```typescript
// backend/repositories/notification.repository.ts
import { PrismaClient } from '@prisma/client';
import novu from '../services/novu.service';

export class NotificationRepository {
  constructor(private prisma: PrismaClient) {}

  async createNotificationLog(
    userId: string,
    workflowId: string,
    payload: any,
    status: 'pending' | 'sent' | 'failed'
  ) {
    return await this.prisma.notificationLog.create({
      data: {
        userId,
        workflowId,
        payload: JSON.stringify(payload),
        status,
        createdAt: new Date(),
      },
    });
  }

  async updateNotificationStatus(
    logId: string,
    status: 'sent' | 'failed',
    error?: string
  ) {
    return await this.prisma.notificationLog.update({
      where: { id: logId },
      data: {
        status,
        error,
        sentAt: status === 'sent' ? new Date() : undefined,
      },
    });
  }

  async getNotificationHistory(userId: string, limit = 50) {
    return await this.prisma.notificationLog.findMany({
      where: { userId },
      orderBy: { createdAt: 'desc' },
      take: limit,
    });
  }
}
```

### 2. Advanced Workflow Patterns

#### 2.1. Multi-Channel Workflow với Fallback

```typescript
// Workflow structure:
// 1. In-App (always)
// 2. Email (primary)
// 3. SMS (fallback nếu email fail)
// 4. Push (optional)

async function sendCriticalNotification(
  userId: string,
  message: string
) {
  await novu.trigger('critical-alert', {
    to: {
      subscriberId: userId,
    },
    payload: {
      message,
      priority: 'high',
    },
    overrides: {
      // Override email provider
      email: {
        from: 'alerts@company.com',
        replyTo: 'support@company.com',
      },
      // Override SMS provider
      sms: {
        from: 'COMPANY',
      },
    },
  });
}
```

#### 2.2. A/B Testing trong Workflows

```typescript
async function sendNotificationWithABTest(
  userId: string,
  variant: 'A' | 'B'
) {
  const workflowId = variant === 'A' 
    ? 'welcome-email-variant-a'
    : 'welcome-email-variant-b';
    
  await novu.trigger(workflowId, {
    to: {
      subscriberId: userId,
    },
    payload: {
      name: 'User',
    },
  });
  
  // Track conversion
  await trackABTestResult(userId, variant);
}
```

#### 2.3. Scheduled Notifications

```typescript
// backend/services/scheduled-notification.service.ts
import { CronJob } from 'cron';
import novu from './novu.service';

// Gửi thông báo nhắc nhở hàng ngày lúc 9:00 AM
const dailyReminderJob = new CronJob(
  '0 9 * * *', // 9:00 AM every day
  async () => {
    const users = await getUsersNeedingReminder();
    
    for (const user of users) {
      await novu.trigger('daily-reminder', {
        to: {
          subscriberId: user.id,
        },
        payload: {
          name: user.firstName,
        },
      });
    }
  }
);

dailyReminderJob.start();
```

### 3. Performance Optimization

#### 3.1. Batch Processing

```typescript
// backend/services/batch-notification.service.ts
import novu from './novu.service';

async function sendBatchNotifications(
  userIds: string[],
  workflowId: string,
  payload: any
) {
  // Chia thành batches nhỏ để tránh rate limit
  const batchSize = 100;
  const batches = [];
  
  for (let i = 0; i < userIds.length; i += batchSize) {
    batches.push(userIds.slice(i, i + batchSize));
  }
  
  // Process từng batch
  for (const batch of batches) {
    await Promise.all(
      batch.map(userId =>
        novu.trigger(workflowId, {
          to: { subscriberId: userId },
          payload,
        })
      )
    );
    
    // Delay giữa các batches
    await new Promise(resolve => setTimeout(resolve, 1000));
  }
}
```

#### 3.2. Caching Subscriber Data

```typescript
// backend/services/cached-novu.service.ts
import { Redis } from 'ioredis';
import novu from './novu.service';

const redis = new Redis(process.env.REDIS_URL);

export class CachedNovuService {
  async getSubscriber(subscriberId: string) {
    const cacheKey = `subscriber:${subscriberId}`;
    
    // Check cache
    const cached = await redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }
    
    // Fetch from Novu
    const subscriber = await novu.subscribers.get(subscriberId);
    
    // Cache for 1 hour
    await redis.setex(cacheKey, 3600, JSON.stringify(subscriber));
    
    return subscriber;
  }
  
  async invalidateSubscriberCache(subscriberId: string) {
    await redis.del(`subscriber:${subscriberId}`);
  }
}
```

#### 3.3. Rate Limiting

```typescript
// backend/middleware/notification-rate-limit.middleware.ts
import rateLimit from 'express-rate-limit';
import { RedisStore } from 'rate-limit-redis';
import { Redis } from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export const notificationRateLimit = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'rl:notifications:',
  }),
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many notification requests, please try again later',
});
```

### 4. Monitoring và Analytics

#### 4.1. Notification Metrics

```typescript
// backend/services/notification-analytics.service.ts
import { PrismaClient } from '@prisma/client';

export class NotificationAnalyticsService {
  constructor(private prisma: PrismaClient) {}
  
  async getDeliveryStats(workflowId: string, dateRange: {
    start: Date;
    end: Date;
  }) {
    return await this.prisma.notificationLog.groupBy({
      by: ['status'],
      where: {
        workflowId,
        createdAt: {
          gte: dateRange.start,
          lte: dateRange.end,
        },
      },
      _count: {
        id: true,
      },
    });
  }
  
  async getOpenRates(workflowId: string) {
    // Integrate với Novu webhooks để track opens
    // Hoặc sử dụng email tracking pixels
  }
  
  async getClickRates(workflowId: string) {
    // Track clicks từ email links
  }
}
```

#### 4.2. Webhook Integration

```typescript
// backend/controllers/webhooks.controller.ts
import { Request, Response } from 'express';
import crypto from 'crypto';

export async function handleNovuWebhook(
  req: Request,
  res: Response
) {
  const signature = req.headers['novu-signature'] as string;
  const payload = JSON.stringify(req.body);
  
  // Verify signature
  const hash = crypto
    .createHmac('sha256', process.env.NOVU_WEBHOOK_SECRET!)
    .update(payload)
    .digest('hex');
    
  if (hash !== signature) {
    return res.status(401).send('Invalid signature');
  }
  
  const event = req.body;
  
  switch (event.type) {
    case 'notification.sent':
      await handleNotificationSent(event);
      break;
    case 'notification.opened':
      await handleNotificationOpened(event);
      break;
    case 'notification.clicked':
      await handleNotificationClicked(event);
      break;
    case 'notification.failed':
      await handleNotificationFailed(event);
      break;
  }
  
  res.status(200).send('OK');
}
```

### 5. Triển Khai Enterprise cho 3 Loại Thông Báo (Senior Level)

#### 5.1. Notification Queue với Channel-Specific Processing

```typescript
// backend/queues/channel-specific-queue.service.ts
import Queue from 'bull';
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const inAppQueue = new Queue('notifications-in-app', {
  redis: { host: process.env.REDIS_HOST },
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 2000 },
  },
});

const webPushQueue = new Queue('notifications-web-push', {
  redis: { host: process.env.REDIS_HOST },
  defaultJobOptions: {
    attempts: 5, // Push cần nhiều retry hơn
    backoff: { type: 'exponential', delay: 5000 },
  },
});

const mobilePushQueue = new Queue('notifications-mobile-push', {
  redis: { host: process.env.REDIS_HOST },
  defaultJobOptions: {
    attempts: 5,
    backoff: { type: 'exponential', delay: 5000 },
  },
});

const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });

// Process In-App notifications (nhanh nhất, ít retry)
inAppQueue.process(10, async (job) => {
  const { workflowId, subscriberId, payload } = job.data;
  return await novu.trigger(workflowId, {
    to: { subscriberId },
    payload,
  });
});

// Process Web Push (cần rate limiting)
webPushQueue.process(5, async (job) => {
  const { workflowId, subscriberId, payload, deviceTokens } = job.data;
  
  // Rate limiting: max 100 notifications/second
  await rateLimitCheck('web-push', 100);
  
  return await novu.trigger(workflowId, {
    to: {
      subscriberId,
      channels: [{
        providerId: ChatOrPushProviderEnum.Fcm,
        credentials: { deviceTokens },
        integrationIdentifier: process.env.FCM_INTEGRATION_ID!,
      }],
    },
    payload,
  });
});

// Process Mobile Push (cần rate limiting và priority)
mobilePushQueue.process(5, async (job) => {
  const { workflowId, subscriberId, payload, deviceTokens, platform } = job.data;
  
  await rateLimitCheck('mobile-push', 50);
  
  const providerId = platform === 'ios' 
    ? ChatOrPushProviderEnum.Apns 
    : ChatOrPushProviderEnum.Fcm;
    
  return await novu.trigger(workflowId, {
    to: {
      subscriberId,
      channels: [{
        providerId,
        credentials: { deviceTokens },
        integrationIdentifier: platform === 'ios' 
          ? process.env.APNS_INTEGRATION_ID!
          : process.env.FCM_INTEGRATION_ID!,
      }],
    },
    payload,
  });
});

export async function queueNotification(
  type: 'in-app' | 'web-push' | 'mobile-push',
  workflowId: string,
  subscriberId: string,
  payload: any,
  options?: {
    priority?: number;
    delay?: number;
    deviceTokens?: string[];
    platform?: 'android' | 'ios';
  }
) {
  const queue = type === 'in-app' ? inAppQueue 
    : type === 'web-push' ? webPushQueue 
    : mobilePushQueue;
    
  return await queue.add(
    { workflowId, subscriberId, payload, ...options },
    {
      priority: options?.priority || 0,
      delay: options?.delay,
    }
  );
}
```

#### 5.2. Device Token Management với Database

```typescript
// backend/services/device-token-manager.service.ts
import { PrismaClient } from '@prisma/client';
import { Novu } from '@novu/api';
import { ChatOrPushProviderEnum } from '@novu/api/models/components';

const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });

export class DeviceTokenManagerService {
  constructor(private prisma: PrismaClient) {}

  /**
   * Lưu device token với metadata vào database
   * Đồng bộ với Novu
   */
  async saveDeviceToken(
    subscriberId: string,
    token: string,
    platform: 'web' | 'android' | 'ios',
    metadata: {
      deviceId?: string;
      deviceName?: string;
      appVersion?: string;
      osVersion?: string;
      lastActive?: Date;
    }
  ) {
    // 1. Lưu vào database
    const deviceToken = await this.prisma.deviceToken.upsert({
      where: {
        subscriberId_token: {
          subscriberId,
          token,
        },
      },
      create: {
        subscriberId,
        token,
        platform,
        deviceId: metadata.deviceId,
        deviceName: metadata.deviceName,
        appVersion: metadata.appVersion,
        osVersion: metadata.osVersion,
        lastActive: metadata.lastActive || new Date(),
        isActive: true,
      },
      update: {
        lastActive: new Date(),
        isActive: true,
      },
    });

    // 2. Đồng bộ với Novu
    await this.syncTokensToNovu(subscriberId, platform);

    return deviceToken;
  }

  /**
   * Đồng bộ tất cả tokens của subscriber lên Novu
   */
  private async syncTokensToNovu(
    subscriberId: string,
    platform: 'web' | 'android' | 'ios'
  ) {
    const tokens = await this.prisma.deviceToken.findMany({
      where: {
        subscriberId,
        platform,
        isActive: true,
      },
    });

    if (tokens.length === 0) return;

    const deviceTokens = tokens.map(t => t.token);
    const providerId = platform === 'ios' 
      ? ChatOrPushProviderEnum.Apns 
      : ChatOrPushProviderEnum.Fcm;
      
    const integrationIdentifier = platform === 'ios'
      ? process.env.APNS_INTEGRATION_ID!
      : process.env.FCM_INTEGRATION_ID!;

    await novu.subscribers.credentials.update(
      {
        providerId,
        credentials: { deviceTokens },
        integrationIdentifier,
      },
      subscriberId
    );
  }

  /**
   * Đánh dấu token không còn active (user logout/uninstall)
   */
  async deactivateToken(subscriberId: string, token: string) {
    await this.prisma.deviceToken.updateMany({
      where: { subscriberId, token },
      data: { isActive: false, deactivatedAt: new Date() },
    });

    // Đồng bộ lại với Novu
    const platform = await this.prisma.deviceToken.findFirst({
      where: { subscriberId, token },
      select: { platform: true },
    });

    if (platform) {
      await this.syncTokensToNovu(subscriberId, platform.platform as any);
    }
  }

  /**
   * Cleanup tokens cũ (không active > 30 ngày)
   */
  async cleanupOldTokens() {
    const thirtyDaysAgo = new Date();
    thirtyDaysAgo.setDate(thirtyDaysAgo.getDate() - 30);

    await this.prisma.deviceToken.deleteMany({
      where: {
        isActive: false,
        deactivatedAt: {
          lt: thirtyDaysAgo,
        },
      },
    });
  }

  /**
   * Lấy thống kê tokens của subscriber
   */
  async getTokenStats(subscriberId: string) {
    const stats = await this.prisma.deviceToken.groupBy({
      by: ['platform', 'isActive'],
      where: { subscriberId },
      _count: { id: true },
    });

    return stats.reduce((acc, stat) => {
      const key = `${stat.platform}_${stat.isActive ? 'active' : 'inactive'}`;
      acc[key] = stat._count.id;
      return acc;
    }, {} as Record<string, number>);
  }
}
```

#### 5.3. Notification Delivery Tracking và Analytics

```typescript
// backend/services/notification-tracking.service.ts
import { PrismaClient } from '@prisma/client';
import { Novu } from '@novu/api';

const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });

export class NotificationTrackingService {
  constructor(private prisma: PrismaClient) {}

  /**
   * Track notification delivery với webhook từ Novu
   */
  async trackDelivery(event: {
    type: 'sent' | 'delivered' | 'opened' | 'clicked' | 'failed';
    notificationId: string;
    subscriberId: string;
    channel: 'in-app' | 'web-push' | 'mobile-push' | 'email' | 'sms';
    timestamp: Date;
    error?: string;
  }) {
    await this.prisma.notificationDelivery.create({
      data: {
        notificationId: event.notificationId,
        subscriberId: event.subscriberId,
        channel: event.channel,
        status: event.type,
        deliveredAt: event.type === 'delivered' ? event.timestamp : null,
        openedAt: event.type === 'opened' ? event.timestamp : null,
        clickedAt: event.type === 'clicked' ? event.timestamp : null,
        failedAt: event.type === 'failed' ? event.timestamp : null,
        error: event.error,
      },
    });
  }

  /**
   * Lấy delivery stats cho workflow
   */
  async getDeliveryStats(
    workflowId: string,
    dateRange: { start: Date; end: Date }
  ) {
    const stats = await this.prisma.notificationDelivery.groupBy({
      by: ['channel', 'status'],
      where: {
        notification: {
          workflowId,
          createdAt: {
            gte: dateRange.start,
            lte: dateRange.end,
          },
        },
      },
      _count: { id: true },
    });

    return stats.reduce((acc, stat) => {
      const key = `${stat.channel}_${stat.status}`;
      acc[key] = stat._count.id;
      return acc;
    }, {} as Record<string, number>);
  }

  /**
   * Tính delivery rate cho từng channel
   */
  async getDeliveryRates(
    workflowId: string,
    dateRange: { start: Date; end: Date }
  ) {
    const stats = await this.getDeliveryStats(workflowId, dateRange);
    
    const rates: Record<string, { sent: number; delivered: number; rate: number }> = {};
    
    ['in-app', 'web-push', 'mobile-push'].forEach(channel => {
      const sent = stats[`${channel}_sent`] || 0;
      const delivered = stats[`${channel}_delivered`] || 0;
      rates[channel] = {
        sent,
        delivered,
        rate: sent > 0 ? (delivered / sent) * 100 : 0,
      };
    });
    
    return rates;
  }
}
```

#### 5.4. Rate Limiting và Throttling

```typescript
// backend/middleware/notification-rate-limit.middleware.ts
import { Redis } from 'ioredis';
import { RateLimiterRedis } from 'rate-limiter-flexible';

const redis = new Redis(process.env.REDIS_URL);

// Rate limiters cho từng channel
const inAppLimiter = new RateLimiterRedis({
  storeClient: redis,
  keyPrefix: 'rl:in-app',
  points: 1000, // 1000 notifications
  duration: 60, // per minute
});

const webPushLimiter = new RateLimiterRedis({
  storeClient: redis,
  keyPrefix: 'rl:web-push',
  points: 100, // 100 notifications
  duration: 60, // per minute
});

const mobilePushLimiter = new RateLimiterRedis({
  storeClient: redis,
  keyPrefix: 'rl:mobile-push',
  points: 50, // 50 notifications
  duration: 60, // per minute
});

export async function checkRateLimit(
  channel: 'in-app' | 'web-push' | 'mobile-push',
  subscriberId: string
): Promise<void> {
  const limiter = channel === 'in-app' ? inAppLimiter
    : channel === 'web-push' ? webPushLimiter
    : mobilePushLimiter;

  try {
    await limiter.consume(subscriberId);
  } catch (rejRes: any) {
    throw new Error(
      `Rate limit exceeded for ${channel}. Retry after ${Math.round(rejRes.msBeforeNext / 1000)}s`
    );
  }
}

// Sử dụng trong service
export class RateLimitedNotificationService {
  async sendInApp(subscriberId: string, workflowId: string, payload: any) {
    await checkRateLimit('in-app', subscriberId);
    return await novu.trigger(workflowId, {
      to: { subscriberId },
      payload,
    });
  }

  async sendWebPush(subscriberId: string, workflowId: string, payload: any) {
    await checkRateLimit('web-push', subscriberId);
    return await novu.trigger(workflowId, {
      to: { subscriberId },
      payload,
    });
  }

  async sendMobilePush(subscriberId: string, workflowId: string, payload: any) {
    await checkRateLimit('mobile-push', subscriberId);
    return await novu.trigger(workflowId, {
      to: { subscriberId },
      payload,
    });
  }
}
```

#### 5.5. Circuit Breaker cho Push Notifications

```typescript
// backend/services/push-circuit-breaker.service.ts
import { Novu } from '@novu/api';

const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });

export class PushCircuitBreakerService {
  private failures: Map<string, { count: number; lastFailure: number }> = new Map();
  private readonly threshold = 5;
  private readonly timeout = 60000; // 1 minute

  async sendWithCircuitBreaker(
    channel: 'web-push' | 'mobile-push',
    workflowId: string,
    subscriberId: string,
    payload: any
  ) {
    const key = `${channel}:${workflowId}`;

    // Check if circuit is open
    if (this.isOpen(key)) {
      throw new Error(`Circuit breaker OPEN for ${key}. Push notifications temporarily disabled.`);
    }

    try {
      const result = await novu.trigger(workflowId, {
        to: { subscriberId },
        payload,
      });

      // Success - reset failure count
      this.onSuccess(key);
      return result;
    } catch (error) {
      this.onFailure(key);
      throw error;
    }
  }

  private isOpen(key: string): boolean {
    const failure = this.failures.get(key);
    if (!failure) return false;

    if (failure.count >= this.threshold) {
      // Check if timeout has passed
      if (Date.now() - failure.lastFailure < this.timeout) {
        return true; // Circuit is OPEN
      } else {
        // Timeout passed, reset
        this.failures.delete(key);
        return false;
      }
    }

    return false;
  }

  private onSuccess(key: string) {
    this.failures.delete(key);
  }

  private onFailure(key: string) {
    const current = this.failures.get(key) || { count: 0, lastFailure: 0 };
    this.failures.set(key, {
      count: current.count + 1,
      lastFailure: Date.now(),
    });
  }
}
```

### 6. Security Best Practices

#### 6.1. Secure Subscriber Hash Generation

```typescript
// backend/utils/subscriber-hash.util.ts
import crypto from 'crypto';

export function generateSubscriberHash(
  subscriberId: string,
  secretKey: string
): string {
  return crypto
    .createHmac('sha256', secretKey)
    .update(subscriberId)
    .digest('hex');
}

// Usage trong API endpoint
export async function getSubscriberHash(
  req: Request,
  res: Response
) {
  const userId = req.user.id;
  const hash = generateSubscriberHash(
    userId,
    process.env.NOVU_SUBSCRIBER_SECRET!
  );
  
  return res.json({ hash });
}
```

#### 5.2. Input Validation

```typescript
// backend/validators/notification.validator.ts
import { z } from 'zod';

export const triggerNotificationSchema = z.object({
  workflowId: z.string().min(1),
  subscriberId: z.string().uuid(),
  payload: z.record(z.any()),
  overrides: z.record(z.any()).optional(),
});

export async function validateNotificationRequest(
  data: unknown
) {
  return triggerNotificationSchema.parse(data);
}
```

---

## Principal Level

### 1. System Design và Scalability

#### 1.1. Multi-Tenant Architecture

```typescript
// backend/services/multi-tenant-novu.service.ts
import { Novu } from '@novu/api';

export class MultiTenantNovuService {
  private clients: Map<string, Novu> = new Map();
  
  getClient(tenantId: string): Novu {
    if (!this.clients.has(tenantId)) {
      const secretKey = this.getTenantSecretKey(tenantId);
      this.clients.set(
        tenantId,
        new Novu({ secretKey })
      );
    }
    
    return this.clients.get(tenantId)!;
  }
  
  private getTenantSecretKey(tenantId: string): string {
    // Lấy secret key từ database hoặc config service
    return process.env[`NOVU_SECRET_${tenantId}`] || '';
  }
  
  async trigger(
    tenantId: string,
    workflowId: string,
    payload: any
  ) {
    const client = this.getClient(tenantId);
    return await client.trigger(workflowId, payload);
  }
}
```

#### 1.2. Notification Routing Strategy

```typescript
// backend/services/notification-router.service.ts
export class NotificationRouterService {
  async routeNotification(
    userId: string,
    notificationType: string,
    data: any
  ) {
    const user = await this.getUser(userId);
    const preferences = await this.getUserPreferences(userId);
    
    // Determine routing strategy
    const strategy = this.determineStrategy(
      notificationType,
      user,
      preferences
    );
    
    switch (strategy) {
      case 'immediate':
        return await this.sendImmediate(userId, notificationType, data);
      case 'batched':
        return await this.queueForBatch(userId, notificationType, data);
      case 'scheduled':
        return await this.scheduleNotification(userId, notificationType, data);
      case 'digest':
        return await this.addToDigest(userId, notificationType, data);
    }
  }
  
  private determineStrategy(
    type: string,
    user: User,
    preferences: Preferences
  ): 'immediate' | 'batched' | 'scheduled' | 'digest' {
    // Business logic để quyết định routing strategy
    if (type === 'critical') return 'immediate';
    if (preferences.digestEnabled) return 'digest';
    if (type === 'marketing') return 'batched';
    return 'scheduled';
  }
}
```

#### 1.3. Distributed Notification System

```typescript
// backend/services/distributed-notification.service.ts
import { Kafka } from 'kafkajs';

export class DistributedNotificationService {
  private kafka: Kafka;
  private producer: any;
  
  constructor() {
    this.kafka = new Kafka({
      clientId: 'notification-service',
      brokers: process.env.KAFKA_BROKERS!.split(','),
    });
    this.producer = this.kafka.producer();
  }
  
  async sendNotification(
    workflowId: string,
    payload: any,
    options?: {
      priority?: 'high' | 'normal' | 'low';
      partition?: number;
    }
  ) {
    await this.producer.send({
      topic: 'notifications',
      messages: [{
        key: payload.subscriberId,
        value: JSON.stringify({
          workflowId,
          payload,
          timestamp: Date.now(),
        }),
        partition: options?.partition,
      }],
    });
  }
  
  async startConsumer() {
    const consumer = this.kafka.consumer({ groupId: 'notification-workers' });
    
    await consumer.subscribe({ topic: 'notifications' });
    
    await consumer.run({
      eachMessage: async ({ message }) => {
        const notification = JSON.parse(message.value!.toString());
        await this.processNotification(notification);
      },
    });
  }
}
```

### 2. Advanced Workflow Orchestration

#### 2.1. Code-First Workflows với @novu/framework

```typescript
// backend/workflows/user-onboarding.workflow.ts
import { workflow } from '@novu/framework';

workflow('user-onboarding', async (step) => {
  // Step 1: Welcome email
  await step.email('welcome-email', async () => {
    return {
      subject: 'Welcome to {{platformName}}!',
      body: 'Hi {{firstName}}, welcome!',
    };
  });
  
  // Step 2: Delay 1 day
  await step.delay('wait-1-day', async () => {
    return {
      unit: 'days',
      amount: 1,
    };
  });
  
  // Step 3: Tutorial email
  await step.email('tutorial-email', async () => {
    return {
      subject: 'Get started with {{platformName}}',
      body: 'Here are some tips to get you started...',
    };
  });
  
  // Step 4: Conditional - Check if user is active
  const isActive = await step.if('check-activity', async () => {
    // Custom logic to check user activity
    return userHasLoggedIn;
  });
  
  if (isActive) {
    // Step 5: Send advanced features email
    await step.email('advanced-features', async () => {
      return {
        subject: 'Discover advanced features',
        body: 'You\'re doing great! Here are advanced features...',
      };
    });
  } else {
    // Step 6: Re-engagement email
    await step.email('re-engagement', async () => {
      return {
        subject: 'We miss you!',
        body: 'Come back and continue your journey...',
      };
    });
  }
});
```

#### 2.2. Dynamic Workflow Generation

```typescript
// backend/services/dynamic-workflow.service.ts
export class DynamicWorkflowService {
  async createWorkflowFromTemplate(
    templateId: string,
    customizations: {
      steps?: any[];
      conditions?: any[];
      delays?: any[];
    }
  ) {
    const template = await this.getWorkflowTemplate(templateId);
    
    const workflow = {
      ...template,
      steps: [
        ...template.steps,
        ...(customizations.steps || []),
      ],
      conditions: [
        ...template.conditions,
        ...(customizations.conditions || []),
      ],
    };
    
    // Create workflow via API
    return await novu.workflows.create(workflow);
  }
}
```

### 3. Enterprise Features

#### 3.1. Compliance và Audit Logging

```typescript
// backend/services/audit-log.service.ts
export class AuditLogService {
  async logNotificationEvent(
    event: {
      type: string;
      userId: string;
      workflowId: string;
      payload: any;
      result: 'success' | 'failure';
      error?: string;
    }
  ) {
    await this.prisma.auditLog.create({
      data: {
        eventType: event.type,
        userId: event.userId,
        workflowId: event.workflowId,
        payload: JSON.stringify(event.payload),
        result: event.result,
        error: event.error,
        timestamp: new Date(),
        ipAddress: event.ipAddress,
        userAgent: event.userAgent,
      },
    });
  }
  
  async getComplianceReport(
    startDate: Date,
    endDate: Date
  ) {
    return {
      totalNotifications: await this.countNotifications(startDate, endDate),
      byChannel: await this.countByChannel(startDate, endDate),
      byStatus: await this.countByStatus(startDate, endDate),
      optOuts: await this.countOptOuts(startDate, endDate),
      dataRetention: await this.getDataRetentionInfo(),
    };
  }
}
```

#### 3.2. Advanced Segmentation

```typescript
// backend/services/segmentation.service.ts
export class SegmentationService {
  async createSegment(
    name: string,
    criteria: {
      userAttributes?: Record<string, any>;
      behavior?: {
        lastActive?: Date;
        totalOrders?: number;
        subscriptionTier?: string;
      };
      tags?: string[];
    }
  ) {
    // Create segment definition
    const segment = await this.prisma.segment.create({
      data: {
        name,
        criteria: JSON.stringify(criteria),
      },
    });
    
    // Calculate segment members
    await this.recalculateSegment(segment.id);
    
    return segment;
  }
  
  async sendToSegment(
    segmentId: string,
    workflowId: string,
    payload: any
  ) {
    const segment = await this.prisma.segment.findUnique({
      where: { id: segmentId },
      include: { members: true },
    });
    
    // Send to all members
    await Promise.all(
      segment!.members.map(member =>
        novu.trigger(workflowId, {
          to: { subscriberId: member.userId },
          payload,
        })
      )
    );
  }
}
```

#### 3.3. Custom Provider Integration

```typescript
// backend/services/custom-provider.service.ts
export class CustomProviderService {
  async registerCustomProvider(
    providerConfig: {
      name: string;
      type: 'email' | 'sms' | 'push';
      apiEndpoint: string;
      apiKey: string;
      transformFunction: (payload: any) => any;
    }
  ) {
    // Register provider với Novu
    // Hoặc implement custom provider adapter
    return await this.createProviderAdapter(providerConfig);
  }
  
  private async createProviderAdapter(config: any) {
    return {
      send: async (payload: any) => {
        const transformedPayload = config.transformFunction(payload);
        
        const response = await fetch(config.apiEndpoint, {
          method: 'POST',
          headers: {
            'Authorization': `Bearer ${config.apiKey}`,
            'Content-Type': 'application/json',
          },
          body: JSON.stringify(transformedPayload),
        });
        
        return response.json();
      },
    };
  }
}
```

### 4. Disaster Recovery và High Availability

#### 4.1. Notification Backup System

```typescript
// backend/services/backup-notification.service.ts
export class BackupNotificationService {
  async sendWithBackup(
    workflowId: string,
    payload: any,
    primaryProvider: 'novu',
    backupProvider: 'sendgrid' | 'twilio' | 'custom'
  ) {
    try {
      // Try primary provider
      return await novu.trigger(workflowId, payload);
    } catch (error) {
      // Log failure
      await this.logProviderFailure(primaryProvider, error);
      
      // Fallback to backup
      return await this.sendViaBackupProvider(
        backupProvider,
        workflowId,
        payload
      );
    }
  }
  
  private async sendViaBackupProvider(
    provider: string,
    workflowId: string,
    payload: any
  ) {
    // Implement backup provider logic
    switch (provider) {
      case 'sendgrid':
        return await this.sendViaSendGrid(payload);
      case 'twilio':
        return await await this.sendViaTwilio(payload);
      default:
        throw new Error('Backup provider not available');
    }
  }
}
```

#### 4.2. Circuit Breaker Pattern

```typescript
// backend/services/circuit-breaker.service.ts
export class CircuitBreakerService {
  private failures: Map<string, number> = new Map();
  private lastFailureTime: Map<string, number> = new Map();
  private readonly threshold = 5;
  private readonly timeout = 60000; // 1 minute
  
  async executeWithCircuitBreaker<T>(
    key: string,
    operation: () => Promise<T>
  ): Promise<T> {
    if (this.isOpen(key)) {
      throw new Error(`Circuit breaker is OPEN for ${key}`);
    }
    
    try {
      const result = await operation();
      this.onSuccess(key);
      return result;
    } catch (error) {
      this.onFailure(key);
      throw error;
    }
  }
  
  private isOpen(key: string): boolean {
    const failures = this.failures.get(key) || 0;
    const lastFailure = this.lastFailureTime.get(key) || 0;
    
    if (failures >= this.threshold) {
      // Check if timeout has passed
      if (Date.now() - lastFailure < this.timeout) {
        return true; // Circuit is OPEN
      } else {
        // Timeout passed, reset
        this.failures.set(key, 0);
        return false; // Circuit is CLOSED
      }
    }
    
    return false;
  }
  
  private onSuccess(key: string) {
    this.failures.set(key, 0);
  }
  
  private onFailure(key: string) {
    const current = this.failures.get(key) || 0;
    this.failures.set(key, current + 1);
    this.lastFailureTime.set(key, Date.now());
  }
}
```

### 5. Triển Khai Enterprise-Scale cho 3 Loại Thông Báo (Principal Level)

#### 5.1. Multi-Tenant Notification System

```typescript
// backend/services/multi-tenant-notification.service.ts
import { Novu } from '@novu/api';
import { PrismaClient } from '@prisma/client';

export class MultiTenantNotificationService {
  private novuClients: Map<string, Novu> = new Map();
  
  constructor(private prisma: PrismaClient) {}

  /**
   * Lấy Novu client cho tenant
   * Mỗi tenant có thể có Novu instance riêng
   */
  private async getNovuClient(tenantId: string): Promise<Novu> {
    if (!this.novuClients.has(tenantId)) {
      const tenant = await this.prisma.tenant.findUnique({
        where: { id: tenantId },
        select: { novuSecretKey: true, novuServerUrl: true },
      });

      if (!tenant?.novuSecretKey) {
        throw new Error(`Tenant ${tenantId} does not have Novu configured`);
      }

      const client = new Novu({
        secretKey: tenant.novuSecretKey,
        serverUrl: tenant.novuServerUrl || undefined,
      });

      this.novuClients.set(tenantId, client);
    }

    return this.novuClients.get(tenantId)!;
  }

  /**
   * Gửi notification với tenant isolation
   */
  async sendNotification(
    tenantId: string,
    channel: 'in-app' | 'web-push' | 'mobile-push',
    workflowId: string,
    subscriberId: string,
    payload: any
  ) {
    const novu = await this.getNovuClient(tenantId);
    
    // Ensure subscriber belongs to tenant
    await this.ensureSubscriberBelongsToTenant(tenantId, subscriberId);

    return await novu.trigger(workflowId, {
      to: { subscriberId },
      payload,
    });
  }

  private async ensureSubscriberBelongsToTenant(
    tenantId: string,
    subscriberId: string
  ) {
    const subscriber = await this.prisma.subscriber.findFirst({
      where: {
        id: subscriberId,
        tenantId,
      },
    });

    if (!subscriber) {
      throw new Error(`Subscriber ${subscriberId} does not belong to tenant ${tenantId}`);
    }
  }
}
```

#### 5.2. Distributed Notification System với Message Queue

```typescript
// backend/services/distributed-notification.service.ts
import { Kafka } from 'kafkajs';
import { Novu } from '@novu/api';

export class DistributedNotificationService {
  private kafka: Kafka;
  private producer: any;
  private novu: Novu;

  constructor() {
    this.kafka = new Kafka({
      clientId: 'notification-service',
      brokers: process.env.KAFKA_BROKERS!.split(','),
    });
    this.producer = this.kafka.producer();
    this.novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
  }

  /**
   * Publish notification event vào Kafka
   * Consumers sẽ xử lý và gửi qua Novu
   */
  async publishNotification(
    channel: 'in-app' | 'web-push' | 'mobile-push',
    workflowId: string,
    subscriberId: string,
    payload: any,
    options?: {
      priority?: 'high' | 'normal' | 'low';
      partition?: number;
    }
  ) {
    await this.producer.send({
      topic: `notifications-${channel}`,
      messages: [{
        key: subscriberId,
        value: JSON.stringify({
          workflowId,
          subscriberId,
          payload,
          timestamp: Date.now(),
          priority: options?.priority || 'normal',
        }),
        partition: options?.partition,
      }],
    });
  }

  /**
   * Consumer xử lý notifications từ Kafka
   */
  async startConsumers() {
    const channels: Array<'in-app' | 'web-push' | 'mobile-push'> = [
      'in-app',
      'web-push',
      'mobile-push',
    ];

    for (const channel of channels) {
      const consumer = this.kafka.consumer({
        groupId: `notification-workers-${channel}`,
      });

      await consumer.subscribe({ topic: `notifications-${channel}` });

      await consumer.run({
        eachMessage: async ({ message }) => {
          const notification = JSON.parse(message.value!.toString());
          await this.processNotification(channel, notification);
        },
      });
    }
  }

  private async processNotification(
    channel: 'in-app' | 'web-push' | 'mobile-push',
    notification: any
  ) {
    try {
      await this.novu.trigger(notification.workflowId, {
        to: { subscriberId: notification.subscriberId },
        payload: notification.payload,
      });
    } catch (error) {
      // Dead letter queue hoặc retry logic
      console.error(`Failed to send ${channel} notification:`, error);
      await this.handleFailedNotification(channel, notification, error);
    }
  }

  private async handleFailedNotification(
    channel: string,
    notification: any,
    error: any
  ) {
    // Publish to dead letter queue
    await this.producer.send({
      topic: `notifications-${channel}-dlq`,
      messages: [{
        key: notification.subscriberId,
        value: JSON.stringify({
          ...notification,
          error: error.message,
          failedAt: Date.now(),
        }),
      }],
    });
  }
}
```

#### 5.3. Notification Routing với Intelligent Channel Selection

```typescript
// backend/services/intelligent-routing.service.ts
import { Novu } from '@novu/api';
import { PrismaClient } from '@prisma/client';

export class IntelligentRoutingService {
  constructor(private prisma: PrismaClient) {}

  /**
   * Intelligent routing: chọn channel tốt nhất dựa trên:
   * - User preferences
   * - Channel availability
   * - Notification priority
   * - Time of day
   * - User activity status
   */
  async routeNotification(
    subscriberId: string,
    notification: {
      type: string;
      priority: 'low' | 'medium' | 'high' | 'critical';
      title: string;
      body: string;
      data?: Record<string, any>;
    }
  ) {
    const subscriber = await this.prisma.subscriber.findUnique({
      where: { id: subscriberId },
      include: {
        preferences: true,
        deviceTokens: { where: { isActive: true } },
        activity: true,
      },
    });

    if (!subscriber) {
      throw new Error(`Subscriber ${subscriberId} not found`);
    }

    // Determine best channels
    const channels = this.determineChannels(
      notification,
      subscriber
    );

    // Send to all selected channels
    const results = await Promise.allSettled(
      channels.map(channel =>
        this.sendToChannel(channel, subscriberId, notification)
      )
    );

    return {
      channels,
      results: results.map((r, i) => ({
        channel: channels[i],
        status: r.status,
        value: r.status === 'fulfilled' ? r.value : null,
        error: r.status === 'rejected' ? r.reason : null,
      })),
    };
  }

  private determineChannels(
    notification: any,
    subscriber: any
  ): Array<'in-app' | 'web-push' | 'mobile-push'> {
    const channels: Array<'in-app' | 'web-push' | 'mobile-push'> = [];

    // In-App: Always include (lowest cost, always available)
    channels.push('in-app');

    // Critical notifications: Use all available channels
    if (notification.priority === 'critical') {
      if (subscriber.deviceTokens.some((t: any) => t.platform === 'web')) {
        channels.push('web-push');
      }
      if (subscriber.deviceTokens.some((t: any) => 
        t.platform === 'android' || t.platform === 'ios'
      )) {
        channels.push('mobile-push');
      }
      return channels;
    }

    // Check user preferences
    const preferences = subscriber.preferences;
    if (preferences?.webPushEnabled && 
        subscriber.deviceTokens.some((t: any) => t.platform === 'web')) {
      channels.push('web-push');
    }
    if (preferences?.mobilePushEnabled &&
        subscriber.deviceTokens.some((t: any) => 
          t.platform === 'android' || t.platform === 'ios'
        )) {
      channels.push('mobile-push');
    }

    // Time-based routing: Don't send push at night (except critical)
    const hour = new Date().getHours();
    if (hour >= 22 || hour < 8) {
      // Remove push channels, keep only in-app
      return ['in-app'];
    }

    return channels;
  }

  private async sendToChannel(
    channel: 'in-app' | 'web-push' | 'mobile-push',
    subscriberId: string,
    notification: any
  ) {
    const workflowId = this.getWorkflowIdForChannel(channel);
    const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });

    return await novu.trigger(workflowId, {
      to: { subscriberId },
      payload: {
        title: notification.title,
        body: notification.body,
        ...notification.data,
      },
    });
  }

  private getWorkflowIdForChannel(
    channel: 'in-app' | 'web-push' | 'mobile-push'
  ): string {
    const workflowMap = {
      'in-app': process.env.WORKFLOW_IN_APP!,
      'web-push': process.env.WORKFLOW_WEB_PUSH!,
      'mobile-push': process.env.WORKFLOW_MOBILE_PUSH!,
    };
    return workflowMap[channel];
  }
}
```

#### 5.4. Notification Batching và Digest Strategy

```typescript
// backend/services/notification-batching.service.ts
import { Novu } from '@novu/api';
import { Redis } from 'ioredis';
import { PrismaClient } from '@prisma/client';

export class NotificationBatchingService {
  private redis: Redis;

  constructor(private prisma: PrismaClient) {
    this.redis = new Redis(process.env.REDIS_URL);
  }

  /**
   * Batch notifications theo digest strategy
   * Group notifications trong time window và gửi 1 lần
   */
  async addToBatch(
    subscriberId: string,
    channel: 'in-app' | 'web-push' | 'mobile-push',
    notification: {
      title: string;
      body: string;
      data?: Record<string, any>;
    },
    batchKey: string, // e.g., 'daily-digest', 'hourly-updates'
    windowMinutes: number = 60
  ) {
    const key = `batch:${subscriberId}:${channel}:${batchKey}`;
    
    // Add notification to batch
    await this.redis.lpush(key, JSON.stringify({
      ...notification,
      timestamp: Date.now(),
    }));

    // Set expiration
    await this.redis.expire(key, windowMinutes * 60);

    // Schedule batch send if not already scheduled
    const scheduled = await this.redis.get(`${key}:scheduled`);
    if (!scheduled) {
      await this.redis.setex(`${key}:scheduled`, windowMinutes * 60, '1');
      
      // Schedule batch processing
      setTimeout(async () => {
        await this.processBatch(subscriberId, channel, batchKey);
      }, windowMinutes * 60 * 1000);
    }
  }

  private async processBatch(
    subscriberId: string,
    channel: 'in-app' | 'web-push' | 'mobile-push',
    batchKey: string
  ) {
    const key = `batch:${subscriberId}:${channel}:${batchKey}`;
    const notifications = await this.redis.lrange(key, 0, -1);
    
    if (notifications.length === 0) return;

    // Parse notifications
    const parsed = notifications.map(n => JSON.parse(n));

    // Create digest notification
    const digest = this.createDigest(parsed, batchKey);

    // Send digest
    const workflowId = this.getDigestWorkflowId(channel);
    const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
    
    await novu.trigger(workflowId, {
      to: { subscriberId },
      payload: digest,
    });

    // Clear batch
    await this.redis.del(key);
    await this.redis.del(`${key}:scheduled`);
  }

  private createDigest(
    notifications: any[],
    batchKey: string
  ): any {
    if (batchKey === 'daily-digest') {
      return {
        title: `Daily Digest: ${notifications.length} notifications`,
        body: this.formatDailyDigest(notifications),
        count: notifications.length,
        items: notifications,
      };
    }

    return {
      title: `${notifications.length} new updates`,
      body: notifications.map(n => n.title).join(', '),
      count: notifications.length,
      items: notifications,
    };
  }

  private formatDailyDigest(notifications: any[]): string {
    const grouped = notifications.reduce((acc, n) => {
      const category = n.data?.category || 'general';
      if (!acc[category]) acc[category] = [];
      acc[category].push(n);
      return acc;
    }, {} as Record<string, any[]>);

    return Object.entries(grouped)
      .map(([category, items]) => 
        `${category}: ${items.length} notifications`
      )
      .join('\n');
  }

  private getDigestWorkflowId(
    channel: 'in-app' | 'web-push' | 'mobile-push'
  ): string {
    const workflowMap = {
      'in-app': process.env.WORKFLOW_DIGEST_IN_APP!,
      'web-push': process.env.WORKFLOW_DIGEST_WEB_PUSH!,
      'mobile-push': process.env.WORKFLOW_DIGEST_MOBILE_PUSH!,
    };
    return workflowMap[channel];
  }
}
```

#### 5.5. A/B Testing cho Notification Channels

```typescript
// backend/services/notification-ab-testing.service.ts
import { Novu } from '@novu/api';
import { PrismaClient } from '@prisma/client';

export class NotificationABTestingService {
  constructor(private prisma: PrismaClient) {}

  /**
   * A/B test notification channels
   * Test xem channel nào có engagement rate cao hơn
   */
  async sendWithABTest(
    subscriberId: string,
    testId: string,
    notification: {
      title: string;
      body: string;
      data?: Record<string, any>;
    }
  ) {
    // Determine variant (A or B) based on subscriber ID
    const variant = this.getVariant(subscriberId, testId);
    
    // Get test configuration
    const test = await this.prisma.abTest.findUnique({
      where: { id: testId },
    });

    if (!test) {
      throw new Error(`AB Test ${testId} not found`);
    }

    // Send notification với variant
    const channels = variant === 'A' 
      ? test.variantAChannels 
      : test.variantBChannels;

    const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY! });
    
    const results = await Promise.allSettled(
      channels.map(channel => {
        const workflowId = this.getWorkflowId(channel);
        return novu.trigger(workflowId, {
          to: { subscriberId },
          payload: notification,
        });
      })
    );

    // Track test assignment
    await this.prisma.abTestAssignment.create({
      data: {
        testId,
        subscriberId,
        variant,
        channels: channels.join(','),
        sentAt: new Date(),
      },
    });

    return {
      variant,
      channels,
      results,
    };
  }

  /**
   * Track engagement (open, click) để tính conversion rate
   */
  async trackEngagement(
    testId: string,
    subscriberId: string,
    event: 'opened' | 'clicked'
  ) {
    await this.prisma.abTestEngagement.create({
      data: {
        testId,
        subscriberId,
        event,
        timestamp: new Date(),
      },
    });
  }

  /**
   * Get AB test results
   */
  async getTestResults(testId: string) {
    const assignments = await this.prisma.abTestAssignment.findMany({
      where: { testId },
    });

    const engagements = await this.prisma.abTestEngagement.findMany({
      where: { testId },
    });

    const variantA = assignments.filter(a => a.variant === 'A');
    const variantB = assignments.filter(a => a.variant === 'B');

    const variantAEngagements = engagements.filter(e =>
      variantA.some(a => a.subscriberId === e.subscriberId)
    );
    const variantBEngagements = engagements.filter(e =>
      variantB.some(a => a.subscriberId === e.subscriberId)
    );

    return {
      variantA: {
        sent: variantA.length,
        opened: variantAEngagements.filter(e => e.event === 'opened').length,
        clicked: variantAEngagements.filter(e => e.event === 'clicked').length,
        openRate: variantA.length > 0 
          ? (variantAEngagements.filter(e => e.event === 'opened').length / variantA.length) * 100
          : 0,
        clickRate: variantA.length > 0
          ? (variantAEngagements.filter(e => e.event === 'clicked').length / variantA.length) * 100
          : 0,
      },
      variantB: {
        sent: variantB.length,
        opened: variantBEngagements.filter(e => e.event === 'opened').length,
        clicked: variantBEngagements.filter(e => e.event === 'clicked').length,
        openRate: variantB.length > 0
          ? (variantBEngagements.filter(e => e.event === 'opened').length / variantB.length) * 100
          : 0,
        clickRate: variantB.length > 0
          ? (variantBEngagements.filter(e => e.event === 'clicked').length / variantB.length) * 100
          : 0,
      },
    };
  }

  private getVariant(subscriberId: string, testId: string): 'A' | 'B' {
    // Consistent hashing để đảm bảo cùng subscriber luôn nhận cùng variant
    const hash = this.hash(`${subscriberId}:${testId}`);
    return hash % 2 === 0 ? 'A' : 'B';
  }

  private hash(str: string): number {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      const char = str.charCodeAt(i);
      hash = ((hash << 5) - hash) + char;
      hash = hash & hash; // Convert to 32bit integer
    }
    return Math.abs(hash);
  }

  private getWorkflowId(channel: 'in-app' | 'web-push' | 'mobile-push'): string {
    const workflowMap = {
      'in-app': process.env.WORKFLOW_IN_APP!,
      'web-push': process.env.WORKFLOW_WEB_PUSH!,
      'mobile-push': process.env.WORKFLOW_MOBILE_PUSH!,
    };
    return workflowMap[channel];
  }
}
```

### 6. Performance Monitoring và Optimization

#### 6.1. Real-time Metrics Dashboard

```typescript
// backend/services/metrics.service.ts
export class MetricsService {
  async getRealTimeMetrics() {
    return {
      notificationsPerSecond: await this.getNotificationsPerSecond(),
      averageDeliveryTime: await this.getAverageDeliveryTime(),
      successRate: await this.getSuccessRate(),
      errorRate: await this.getErrorRate(),
      queueSize: await this.getQueueSize(),
      activeWorkers: await this.getActiveWorkers(),
    };
  }
  
  async trackNotificationPerformance(
    workflowId: string,
    startTime: number,
    endTime: number,
    success: boolean
  ) {
    const duration = endTime - startTime;
    
    await this.redis.zadd(
      `metrics:${workflowId}:duration`,
      duration,
      Date.now()
    );
    
    await this.redis.incr(
      `metrics:${workflowId}:${success ? 'success' : 'failure'}`
    );
  }
}
```

#### 5.2. Auto-scaling Notification Workers

```typescript
// backend/services/auto-scaling.service.ts
export class AutoScalingService {
  async adjustWorkerCount() {
    const queueSize = await this.getQueueSize();
    const currentWorkers = await this.getCurrentWorkerCount();
    const targetWorkers = this.calculateTargetWorkers(queueSize);
    
    if (targetWorkers > currentWorkers) {
      await this.scaleUp(targetWorkers - currentWorkers);
    } else if (targetWorkers < currentWorkers) {
      await this.scaleDown(currentWorkers - targetWorkers);
    }
  }
  
  private calculateTargetWorkers(queueSize: number): number {
    const messagesPerWorker = 100;
    const minWorkers = 2;
    const maxWorkers = 20;
    
    const calculated = Math.ceil(queueSize / messagesPerWorker);
    
    return Math.max(minWorkers, Math.min(maxWorkers, calculated));
  }
}
```

---

## Tổng Kết

### Checklist theo Level

#### Junior
- [x] Hiểu cơ bản về Novu
- [x] Cài đặt và cấu hình cơ bản
- [x] Tích hợp Inbox component
- [x] Tạo và gửi thông báo đơn giản
- [x] Quản lý subscribers cơ bản

#### Middle
- [x] Workflows với nhiều steps
- [x] Customization Inbox component
- [x] Quản lý preferences
- [x] Topics và segmentation
- [x] Error handling

#### Senior
- [x] Architecture patterns
- [x] Performance optimization
- [x] Monitoring và analytics
- [x] Security best practices
- [x] Advanced workflow patterns

#### Principal
- [x] System design và scalability
- [x] Multi-tenant architecture
- [x] Enterprise features
- [x] Disaster recovery
- [x] Performance monitoring

---

## Tài Liệu Tham Khảo

- [Novu Official Documentation](https://docs.novu.co)
- [Novu GitHub Repository](https://github.com/novuhq/novu)
- [Novu API Reference](https://docs.novu.co/api-reference)
- [Novu Framework Documentation](https://docs.novu.co/framework)

---

**Lưu ý:** Tài liệu này được tạo dựa trên thông tin từ các nguồn chính thức của Novu và best practices trong ngành. Code examples có thể cần điều chỉnh tùy theo version cụ thể của Novu SDK bạn đang sử dụng.

