# Nghiên Cứu: Hệ Thống Thông Báo Web và Lưu Trữ Thông Báo

**Ngày nghiên cứu:** 26/11/2025  
**Mục đích:** Tìm hiểu cách tạo thông báo trong trang web, lưu trữ thông báo để người dùng đọc sau, và các thư viện mã nguồn mở/free tier hỗ trợ

---

## A. Tổng Quan

### 1. Các Loại Thông Báo Web

#### 1.1. Web Push Notifications
- **Định nghĩa:** Thông báo được gửi từ server đến trình duyệt ngay cả khi người dùng không mở website
- **Công nghệ:** Sử dụng Web Push API và Service Workers
- **Đặc điểm:**
  - Hoạt động khi trình duyệt đang chạy (không cần mở tab)
  - Yêu cầu HTTPS
  - Cần xin quyền từ người dùng
  - Hỗ trợ trên Chrome, Firefox, Edge, Safari (iOS 16.4+)

#### 1.2. In-Page Notifications
- **Định nghĩa:** Thông báo hiển thị trong trang web khi người dùng đang truy cập
- **Công nghệ:** JavaScript, DOM manipulation
- **Đặc điểm:**
  - Không cần quyền đặc biệt
  - Chỉ hiển thị khi trang web đang mở
  - Có thể lưu trữ trong localStorage/sessionStorage

#### 1.3. Notification Inbox/Center
- **Định nghĩa:** Hệ thống lưu trữ và hiển thị tất cả thông báo để người dùng đọc sau
- **Đặc điểm:**
  - Lưu trữ trên server
  - Đồng bộ giữa các thiết bị
  - Có thể đánh dấu đã đọc/chưa đọc
  - Hỗ trợ phân loại và tìm kiếm

---

## B. Cách Tạo Thông Báo Trong Trang Web

### 1. Sử dụng Notifications API (Browser Native)

#### 1.1. Yêu Cầu Quyền

```javascript
// Kiểm tra hỗ trợ
if ('Notification' in window) {
  // Yêu cầu quyền
  Notification.requestPermission().then(permission => {
    if (permission === 'granted') {
      // Có thể gửi thông báo
    }
  });
}
```

#### 1.2. Hiển Thị Thông Báo

```javascript
// Thông báo đơn giản
const notification = new Notification('Tiêu đề', {
  body: 'Nội dung thông báo',
  icon: '/path/to/icon.png',
  badge: '/path/to/badge.png',
  tag: 'notification-id', // Để thay thế thông báo cũ cùng tag
  requireInteraction: false, // Tự động đóng sau vài giây
  data: {
    url: '/path/to/page'
  }
});

// Xử lý khi click vào thông báo
notification.onclick = function(event) {
  event.preventDefault();
  window.open('/path/to/page', '_blank');
  notification.close();
};
```

### 2. Sử dụng Service Worker cho Push Notifications

#### 2.1. Đăng Ký Service Worker

```javascript
// Đăng ký service worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(registration => {
      console.log('Service Worker đã đăng ký');
    });
}
```

#### 2.2. Xử Lý Push Event trong Service Worker

```javascript
// sw.js
self.addEventListener('push', event => {
  const data = event.data ? event.data.json() : {};
  
  const options = {
    body: data.body || 'Bạn có thông báo mới',
    icon: data.icon || '/icon.png',
    badge: data.badge || '/badge.png',
    tag: data.tag || 'default',
    data: data.url || '/',
    requireInteraction: data.requireInteraction || false
  };
  
  event.waitUntil(
    self.registration.showNotification(data.title || 'Thông báo', options)
  );
});

// Xử lý khi click vào thông báo
self.addEventListener('notificationclick', event => {
  event.notification.close();
  
  event.waitUntil(
    clients.openWindow(event.notification.data || '/')
  );
});
```

### 3. Lưu Trữ Thông Báo Để Đọc Sau

#### 3.1. Lưu Trữ Trên Server (Khuyến Nghị)

**Kiến trúc:**
```
Client → Server API → Database
  ↓
Service Worker nhận push → Lưu vào IndexedDB/localStorage
  ↓
Khi user mở web → Đồng bộ từ server → Hiển thị trong inbox
```

**Ví dụ API:**

```javascript
// Lưu thông báo khi nhận được push
self.addEventListener('push', async event => {
  const data = event.data.json();
  
  // Hiển thị thông báo
  await self.registration.showNotification(data.title, {
    body: data.body,
    data: data
  });
  
  // Lưu vào IndexedDB để đọc sau
  await saveNotificationToIndexedDB(data);
});

// Lưu vào IndexedDB
async function saveNotificationToIndexedDB(notification) {
  const db = await openDB('notifications', 1);
  await db.add('notifications', {
    id: Date.now(),
    title: notification.title,
    body: notification.body,
    icon: notification.icon,
    url: notification.url,
    read: false,
    createdAt: new Date()
  });
}

// Đồng bộ với server khi user mở web
async function syncNotifications() {
  const response = await fetch('/api/notifications');
  const notifications = await response.json();
  
  // Lưu vào IndexedDB
  const db = await openDB('notifications', 1);
  for (const notif of notifications) {
    await db.put('notifications', notif);
  }
}
```

#### 3.2. Lưu Trữ Trên Client (IndexedDB)

```javascript
// Mở database
function openDB() {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open('NotificationDB', 1);
    
    request.onerror = () => reject(request.error);
    request.onsuccess = () => resolve(request.result);
    
    request.onupgradeneeded = event => {
      const db = event.target.result;
      if (!db.objectStoreNames.contains('notifications')) {
        const store = db.createObjectStore('notifications', {
          keyPath: 'id',
          autoIncrement: true
        });
        store.createIndex('read', 'read', { unique: false });
        store.createIndex('createdAt', 'createdAt', { unique: false });
      }
    };
  });
}

// Lưu thông báo
async function saveNotification(notification) {
  const db = await openDB();
  const transaction = db.transaction(['notifications'], 'readwrite');
  const store = transaction.objectStore('notifications');
  
  await store.add({
    title: notification.title,
    body: notification.body,
    icon: notification.icon,
    url: notification.url,
    read: false,
    createdAt: new Date()
  });
}

// Lấy tất cả thông báo
async function getAllNotifications() {
  const db = await openDB();
  const transaction = db.transaction(['notifications'], 'readonly');
  const store = transaction.objectStore('notifications');
  const index = store.index('createdAt');
  
  return await index.getAll();
}

// Đánh dấu đã đọc
async function markAsRead(id) {
  const db = await openDB();
  const transaction = db.transaction(['notifications'], 'readwrite');
  const store = transaction.objectStore('notifications');
  const notification = await store.get(id);
  notification.read = true;
  await store.put(notification);
}
```

---

## C. Các Thư Viện và Dịch Vụ Mã Nguồn Mở / Free Tier

### 1. MagicBell ⭐ (Khuyến Nghị)

**Website:** https://www.magicbell.com  
**License:** Commercial (có free tier)  
**GitHub:** https://github.com/magicbell-io/magicbell

#### Đặc Điểm:
- ✅ **Free tier:** 1,000 notifications/tháng miễn phí
- ✅ Hỗ trợ Web Push Notifications
- ✅ Notification Inbox sẵn có
- ✅ React, Vue, Angular components
- ✅ Real-time updates
- ✅ Lưu trữ thông báo trên server
- ✅ Hỗ trợ đa kênh (email, SMS, push)

#### Cài Đặt:

```bash
npm install @magicbell/react
# hoặc
npm install @magicbell/vue
```

#### Sử Dụng:

```jsx
// React
import { MagicBellProvider, FloatingInbox } from '@magicbell/react';

function App() {
  return (
    <MagicBellProvider apiKey="YOUR_API_KEY" userEmail="user@example.com">
      <FloatingInbox />
    </MagicBellProvider>
  );
}
```

#### Pricing:
- **Free:** 1,000 notifications/tháng
- **Starter:** $99/tháng (10,000 notifications)
- **Growth:** $299/tháng (50,000 notifications)

---

### 2. Novu ⭐ (Khuyến Nghị - Open Source)

**Website:** https://novu.co  
**License:** MIT (Open Source)  
**GitHub:** https://github.com/novuhq/novu

#### Đặc Điểm:
- ✅ **Hoàn toàn mã nguồn mở** (MIT License)
- ✅ **Self-hosted** miễn phí
- ✅ **Cloud free tier:** 10,000 notifications/tháng
- ✅ Notification Inbox component
- ✅ Hỗ trợ đa kênh (email, SMS, push, in-app)
- ✅ React, Vue, Angular, Svelte
- ✅ Workflow builder

#### Cài Đặt:

```bash
npm install @novu/react
# hoặc
npm install @novu/vue
```

#### Sử Dụng:

```jsx
// React
import { NovuProvider, PopoverNotificationCenter, NotificationBell } from '@novu/react';

function App() {
  return (
    <NovuProvider
      applicationIdentifier="YOUR_APP_ID"
      subscriberId="USER_ID"
    >
      <PopoverNotificationCenter>
        {({ unseenCount }) => <NotificationBell unseenCount={unseenCount} />}
      </PopoverNotificationCenter>
    </NovuProvider>
  );
}
```

#### Pricing:
- **Open Source:** Miễn phí (self-hosted)
- **Cloud Free:** 10,000 notifications/tháng
- **Business:** $99/tháng (100,000 notifications)

---

### 3. Courier

**Website:** https://www.courier.com  
**License:** Commercial (có free tier)  
**GitHub:** https://github.com/trycourier

#### Đặc Điểm:
- ✅ **Free tier:** 10,000 notifications/tháng
- ✅ React Inbox component
- ✅ Hỗ trợ đa kênh
- ✅ Template builder

#### Cài Đặt:

```bash
npm install @trycourier/react-inbox
```

#### Pricing:
- **Free:** 10,000 notifications/tháng
- **Pro:** $99/tháng (100,000 notifications)

---

### 4. Apprise API (Open Source)

**Website:** https://github.com/caronc/apprise-api  
**License:** MIT  
**GitHub:** https://github.com/caronc/apprise-api

#### Đặc Điểm:
- ✅ **Hoàn toàn mã nguồn mở** (MIT License)
- ✅ **Self-hosted** miễn phí
- ✅ Hỗ trợ 100+ notification services
- ✅ REST API
- ✅ Docker support
- ⚠️ Không có UI inbox sẵn (chỉ API)

#### Cài Đặt (Docker):

```bash
docker run -d \
  --name=apprise \
  -p 8000:8000 \
  -v /path/to/config:/config \
  caronc/apprise:latest
```

#### Sử Dụng:

```javascript
// Gửi thông báo
fetch('http://localhost:8000/notify/', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    urls: 'mailto://user:pass@gmail.com',
    body: 'Nội dung thông báo',
    title: 'Tiêu đề'
  })
});
```

---

### 5. Notiflix (Open Source - Client-side Only)

**Website:** https://notiflix.github.io  
**License:** MIT  
**GitHub:** https://github.com/notiflix/Notiflix

#### Đặc Điểm:
- ✅ **Hoàn toàn mã nguồn mở** (MIT License)
- ✅ Client-side notifications
- ✅ Không cần server
- ⚠️ Không lưu trữ thông báo (chỉ hiển thị)
- ⚠️ Không hỗ trợ push notifications

#### Cài Đặt:

```bash
npm install notiflix
```

#### Sử Dụng:

```javascript
import { Notify } from 'notiflix';

Notify.success('Thông báo thành công');
Notify.failure('Thông báo lỗi');
Notify.info('Thông báo thông tin');
```

---

### 6. Pushpad

**Website:** https://pushpad.xyz  
**License:** Commercial (có free tier)

#### Đặc Điểm:
- ✅ **Free tier:** 1 tháng miễn phí
- ✅ Web Push Notifications
- ✅ JavaScript SDK
- ⚠️ Không có inbox sẵn (chỉ push)

#### Pricing:
- **Trial:** 1 tháng miễn phí
- **Starter:** $9/tháng (10,000 subscribers)

---

### 7. VWO Engage (Free Tier)

**Website:** https://vwo.com/engage  
**License:** Commercial (có free tier)

#### Đặc Điểm:
- ✅ **Free tier:** Có sẵn
- ✅ Web Push Notifications
- ✅ Analytics
- ⚠️ Giới hạn tính năng ở free tier

---

## D. So Sánh Các Giải Pháp

| Giải Pháp | License | Free Tier | Inbox UI | Push API | Self-Hosted | Khuyến Nghị |
|-----------|---------|-----------|----------|----------|-------------|--------------|
| **Novu** | MIT | 10K/tháng | ✅ | ✅ | ✅ | ⭐⭐⭐⭐⭐ |
| **MagicBell** | Commercial | 1K/tháng | ✅ | ✅ | ❌ | ⭐⭐⭐⭐ |
| **Courier** | Commercial | 10K/tháng | ✅ | ✅ | ❌ | ⭐⭐⭐⭐ |
| **Apprise API** | MIT | Unlimited | ❌ | ❌ | ✅ | ⭐⭐⭐ |
| **Notiflix** | MIT | Unlimited | ❌ | ❌ | ✅ | ⭐⭐ |
| **Pushpad** | Commercial | 1 tháng | ❌ | ✅ | ❌ | ⭐⭐⭐ |

---

## E. Kiến Trúc Hệ Thống Thông Báo Hoàn Chỉnh

### 1. Kiến Trúc Tổng Quan

```
┌─────────────┐
│   Client    │
│  (Browser)  │
└──────┬──────┘
       │
       ├──► Service Worker (Push Handler)
       │
       ├──► IndexedDB (Local Storage)
       │
       └──► Notification Inbox UI
              │
              ▼
       ┌─────────────┐
       │   Backend   │
       │    API      │
       └──────┬──────┘
              │
              ├──► Database (Notifications)
              │
              └──► Push Service (FCM/VAPID)
```

### 2. Luồng Hoạt Động

#### 2.1. Đăng Ký Push Notifications

```javascript
// 1. Đăng ký service worker
const registration = await navigator.serviceWorker.register('/sw.js');

// 2. Yêu cầu quyền
const permission = await Notification.requestPermission();

// 3. Tạo push subscription
const subscription = await registration.pushManager.subscribe({
  userVisibleOnly: true,
  applicationServerKey: VAPID_PUBLIC_KEY
});

// 4. Gửi subscription lên server
await fetch('/api/push/subscribe', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(subscription)
});
```

#### 2.2. Gửi Thông Báo từ Server

```javascript
// Backend (Node.js với web-push library)
const webpush = require('web-push');

webpush.setVapidDetails(
  'mailto:your-email@example.com',
  VAPID_PUBLIC_KEY,
  VAPID_PRIVATE_KEY
);

// Lưu thông báo vào database
const notification = await db.notifications.create({
  userId: user.id,
  title: 'Thông báo mới',
  body: 'Nội dung thông báo',
  url: '/path/to/page',
  read: false
});

// Gửi push notification
const payload = JSON.stringify({
  title: notification.title,
  body: notification.body,
  url: notification.url,
  notificationId: notification.id
});

await webpush.sendNotification(subscription, payload);
```

#### 2.3. Nhận và Lưu Thông Báo

```javascript
// Service Worker (sw.js)
self.addEventListener('push', async event => {
  const data = event.data.json();
  
  // Hiển thị thông báo
  await self.registration.showNotification(data.title, {
    body: data.body,
    data: data
  });
  
  // Lưu vào IndexedDB
  await saveToIndexedDB(data);
});

// Đồng bộ với server khi mở web
self.addEventListener('message', async event => {
  if (event.data.type === 'SYNC_NOTIFICATIONS') {
    const notifications = await fetch('/api/notifications').then(r => r.json());
    await syncToIndexedDB(notifications);
  }
});
```

#### 2.4. Hiển Thị Notification Inbox

```javascript
// Component React/Vue
async function NotificationInbox() {
  const [notifications, setNotifications] = useState([]);
  
  useEffect(() => {
    // Lấy từ IndexedDB (offline-first)
    loadFromIndexedDB().then(setNotifications);
    
    // Đồng bộ với server
    syncWithServer().then(serverNotifications => {
      setNotifications(serverNotifications);
      saveToIndexedDB(serverNotifications);
    });
  }, []);
  
  return (
    <div className="notification-inbox">
      {notifications.map(notif => (
        <NotificationItem
          key={notif.id}
          notification={notif}
          onRead={() => markAsRead(notif.id)}
        />
      ))}
    </div>
  );
}
```

---

## F. Best Practices

### 1. UX/UI

- ✅ **Xin quyền đúng thời điểm:** Không xin ngay khi vào trang, đợi user tương tác
- ✅ **Giải thích giá trị:** Cho user biết họ sẽ nhận được gì
- ✅ **Dễ dàng tắt:** Luôn có nút unsubscribe rõ ràng
- ✅ **Badge counter:** Hiển thị số thông báo chưa đọc
- ✅ **Grouping:** Nhóm thông báo cùng loại

### 2. Performance

- ✅ **Lazy loading:** Chỉ tải thông báo khi cần
- ✅ **Pagination:** Phân trang cho inbox lớn
- ✅ **IndexedDB caching:** Cache để hoạt động offline
- ✅ **Debounce sync:** Tránh sync quá nhiều

### 3. Security

- ✅ **HTTPS bắt buộc:** Push API chỉ hoạt động trên HTTPS
- ✅ **VAPID keys:** Sử dụng VAPID để xác thực
- ✅ **User consent:** Luôn xin phép trước
- ✅ **Rate limiting:** Giới hạn số thông báo gửi

---

## G. Kết Luận và Khuyến Nghị

### 1. Cho Dự Án Nhỏ/Startup

**Khuyến nghị:** **Novu** hoặc **MagicBell**
- Novu: Open source, self-hosted miễn phí, free tier 10K/tháng
- MagicBell: Dễ setup, UI đẹp, free tier 1K/tháng

### 2. Cho Dự Án Lớn/Enterprise

**Khuyến nghị:** **Novu (Self-hosted)** hoặc **Courier**
- Kiểm soát hoàn toàn dữ liệu
- Không giới hạn notifications
- Tùy biến cao

### 3. Cho Dự Án Tự Build

**Stack khuyến nghị:**
- **Frontend:** React/Vue + IndexedDB
- **Backend:** Node.js + PostgreSQL/MongoDB
- **Push Service:** web-push library + VAPID
- **Real-time:** WebSocket hoặc Server-Sent Events

---

## H. Tài Liệu Tham Khảo

1. **Web Push API Specification:** https://www.w3.org/TR/push-api/
2. **Notifications API:** https://notifications.spec.whatwg.org/
3. **Service Workers:** https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
4. **Novu Documentation:** https://docs.novu.co
5. **MagicBell Documentation:** https://www.magicbell.com/docs
6. **web-push Library:** https://github.com/web-push-libs/web-push

---

**Ghi chú:** Tài liệu này được tạo từ kết quả research ngày 26/11/2025. Các thông tin về pricing và features có thể thay đổi, vui lòng kiểm tra website chính thức để có thông tin mới nhất.

