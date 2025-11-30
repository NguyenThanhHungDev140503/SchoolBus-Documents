# Nghiên Cứu Push Notification với NestJS

**Ngày tạo:** 2025-01-27  
**Mục đích:** Nghiên cứu chi tiết về implementation push notification trong NestJS backend, tập trung vào Firebase Cloud Messaging (FCM) và best practices

---

## Tổng Quan

Push notification là một tính năng quan trọng trong hệ thống School Bus Management, cho phép gửi thông báo real-time đến mobile app của phụ huynh về:
- Xe buýt đã đến điểm đón
- Thay đổi lịch trình
- Thông báo khẩn cấp
- Cập nhật vị trí xe buýt

---

## 1. Firebase Cloud Messaging (FCM) - Lựa Chọn Chính

### 1.1. Tại Sao Chọn FCM?

**Ưu điểm:**
- ✅ **Hoàn toàn miễn phí** - Không giới hạn số lượng push notifications
- ✅ Hỗ trợ đầy đủ Android, iOS, và **Web Push** (trình duyệt web)
- ✅ Tích hợp tốt với NestJS
- ✅ Hỗ trợ rich notifications (hình ảnh, âm thanh, badge)
- ✅ Hỗ trợ topic-based và device token targeting
- ✅ Analytics và tracking tích hợp
- ✅ Reliable delivery với retry mechanism tự động
- ✅ Batch sending (lên đến 500 messages/batch)
- ✅ **Web Push hoạt động ngay cả khi tab đóng** (nhờ Service Worker)

**Free Tier:**
- Unlimited push notifications
- Không có giới hạn về số lượng messages
- Không có giới hạn về số lượng devices

### 1.2. Cài Đặt

```bash
yarn add firebase-admin
```

### 1.3. Tài Liệu Tham Khảo

- **Context7 Library ID:** `/firebase/firebase-admin-node`
- **Code Snippets:** 237
- **Source Reputation:** High
- **Benchmark Score:** 82.2
- **Official Docs:** https://firebase.google.com/docs/cloud-messaging

### 1.4. Web Push Notifications - Hỗ Trợ Ứng Dụng Web

**Có, FCM hỗ trợ đầy đủ Web Push Notifications!**

#### Cách Hoạt Động

1. **Service Worker Required:**
   - Web Push cần Service Worker để nhận notifications khi tab đóng
   - Service Worker chạy background, độc lập với web page

2. **Browser Support:**
   - ✅ Chrome/Edge (Windows, macOS, Android)
   - ✅ Firefox (Windows, macOS, Android)
   - ✅ Safari (macOS, iOS 16.4+)
   - ✅ Opera
   - ⚠️ Safari iOS có giới hạn (chỉ hoạt động khi app được add to home screen)

3. **User Permission:**
   - Browser sẽ hỏi user permission trước khi subscribe
   - User có thể block/allow notifications

4. **Flow:**
   ```
   Frontend (React) 
   → Request Permission 
   → Get FCM Token 
   → Send Token to Backend
   → Backend stores token
   → Backend sends notification via FCM
   → FCM → Browser Push Service
   → Service Worker receives push
   → Display notification
   ```

#### So Sánh Web Push vs Mobile Push

| Feature | Web Push | Mobile Push |
|---------|----------|-------------|
| **Hoạt động khi app đóng** | ✅ Có (Service Worker) | ✅ Có |
| **Cần Service Worker** | ✅ Bắt buộc | ❌ Không |
| **Browser Support** | Hầu hết browsers | N/A |
| **Platform** | Web browsers | Native apps |
| **Token Type** | FCM Web Token | FCM Device Token |
| **Implementation** | Frontend + Service Worker | Native SDK |

#### Backend Implementation (Giống nhau)

**Backend code giống hệt cho cả Web và Mobile:**
- Cùng FCM Admin SDK
- Cùng API `admin.messaging().send()`
- Chỉ khác ở `webpush` config thay vì `android`/`apns`

---

## 2. Kiến Trúc Service trong NestJS

### 2.1. Module Structure Đề Xuất

```
notification/
├── notification.module.ts
├── notification.service.ts          # Main service (existing)
├── push-notification.service.ts     # NEW: FCM service
├── push-notification.module.ts      # NEW: FCM module
├── dto/
│   ├── send-push-notification.dto.ts
│   └── push-notification-response.dto.ts
└── interfaces/
    └── push-message.interface.ts
```

### 2.2. Service Architecture

```typescript
// Push Notification Service sẽ là một service riêng biệt
// được inject vào NotificationService chính
```

**Separation of Concerns:**
- `NotificationService`: Quản lý notifications trong database
- `PushNotificationService`: Xử lý gửi push notifications qua FCM
- Tách biệt để dễ test và maintain

---

## 3. Implementation Patterns

### 3.1. Firebase Admin Initialization

**File:** `push-notification.module.ts`

```typescript
import { Module, Global } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import * as admin from 'firebase-admin';

@Global()
@Module({
  imports: [ConfigModule],
  providers: [
    {
      provide: 'FIREBASE_ADMIN',
      inject: [ConfigService],
      useFactory: (configService: ConfigService) => {
        const serviceAccount = {
          projectId: configService.get<string>('FIREBASE_PROJECT_ID'),
          privateKey: configService
            .get<string>('FIREBASE_PRIVATE_KEY')
            ?.replace(/\\n/g, '\n'),
          clientEmail: configService.get<string>('FIREBASE_CLIENT_EMAIL'),
        };

        if (!admin.apps.length) {
          admin.initializeApp({
            credential: admin.credential.cert(serviceAccount),
          });
        }

        return admin;
      },
    },
  ],
  exports: ['FIREBASE_ADMIN'],
})
export class PushNotificationModule {}
```

### 3.2. Push Notification Service

**File:** `push-notification.service.ts`

```typescript
import { Injectable, Inject, Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as admin from 'firebase-admin';
import { SendPushNotificationDto } from './dto/send-push-notification.dto';

@Injectable()
export class PushNotificationService {
  private readonly logger = new Logger(PushNotificationService.name);
  private readonly messaging: admin.messaging.Messaging;

  constructor(
    @Inject('FIREBASE_ADMIN') private readonly firebaseAdmin: typeof admin,
    private readonly configService: ConfigService,
  ) {
    this.messaging = this.firebaseAdmin.messaging();
  }

  /**
   * Send push notification to a single device
   * Supports: Android, iOS, and Web Push
   */
  async sendToDevice(
    token: string,
    dto: SendPushNotificationDto,
    platform?: 'android' | 'ios' | 'web',
  ): Promise<string> {
    try {
      const message: admin.messaging.Message = {
        token,
        notification: {
          title: dto.title,
          body: dto.body,
          imageUrl: dto.imageUrl,
        },
        data: this.convertDataToString(dto.data),
      };

      // Platform-specific configs
      if (platform === 'web' || !platform) {
        // Web Push config (works for all platforms if not specified)
        message.webpush = {
          notification: {
            title: dto.title,
            body: dto.body,
            icon: dto.icon || '/icons/icon-192x192.png',
            badge: dto.badgeIcon || '/icons/badge-72x72.png',
            image: dto.imageUrl,
            requireInteraction: dto.requireInteraction || false,
            silent: dto.silent || false,
          },
          fcmOptions: {
            link: dto.clickAction || dto.webUrl || '/',
          },
        };
      }

      if (platform === 'android' || !platform) {
        message.android = {
          priority: dto.priority || 'high',
          notification: {
            channelId: dto.androidChannelId || 'default',
            sound: dto.sound || 'default',
            color: dto.color || '#FF0000',
            clickAction: dto.clickAction,
          },
        };
      }

      if (platform === 'ios' || !platform) {
        message.apns = {
          payload: {
            aps: {
              sound: dto.sound || 'default',
              badge: dto.badge,
              category: dto.category,
            },
          },
        };
      }

      const response = await this.messaging.send(message);
      this.logger.log(`Push notification sent successfully: ${response}`);
      return response;
    } catch (error) {
      this.handleError(error, token);
      throw error;
    }
  }

  /**
   * Send push notification to multiple devices (batch)
   * Max 500 messages per batch
   */
  async sendToMultipleDevices(
    tokens: string[],
    dto: SendPushNotificationDto,
  ): Promise<{
    successCount: number;
    failureCount: number;
    responses: Array<{
      token: string;
      success: boolean;
      messageId?: string;
      error?: { code: string; message: string };
    }>;
  }> {
    try {
      const messages: admin.messaging.Message[] = tokens.map((token) => ({
        token,
        notification: {
          title: dto.title,
          body: dto.body,
          imageUrl: dto.imageUrl,
        },
        data: this.convertDataToString(dto.data),
        android: {
          priority: dto.priority || 'high',
          notification: {
            channelId: dto.androidChannelId || 'default',
            sound: dto.sound || 'default',
            color: dto.color || '#FF0000',
            clickAction: dto.clickAction,
          },
        },
        apns: {
          payload: {
            aps: {
              sound: dto.sound || 'default',
              badge: dto.badge,
              category: dto.category,
            },
          },
        },
      }));

      // Split into batches of 500
      const batches = this.chunkArray(messages, 500);
      const results = [];

      for (const batch of batches) {
        const batchResponse = await this.messaging.sendEach(batch);
        results.push(batchResponse);
      }

      // Aggregate results
      const aggregated = this.aggregateBatchResults(tokens, results);
      
      this.logger.log(
        `Batch push: ${aggregated.successCount} successful, ${aggregated.failureCount} failed`,
      );
      
      return aggregated;
    } catch (error) {
      this.logger.error(`Error sending batch push notifications: ${error.message}`);
      throw error;
    }
  }

  /**
   * Send push notification to a topic
   */
  async sendToTopic(
    topic: string,
    dto: SendPushNotificationDto,
  ): Promise<string> {
    try {
      const message: admin.messaging.Message = {
        topic,
        notification: {
          title: dto.title,
          body: dto.body,
          imageUrl: dto.imageUrl,
        },
        data: this.convertDataToString(dto.data),
        android: {
          priority: dto.priority || 'high',
          ttl: dto.ttl || 86400 * 1000, // 24 hours default
          notification: {
            channelId: dto.androidChannelId || 'default',
            tag: dto.tag,
            color: dto.color || '#FF0000',
            sound: dto.sound || 'default',
          },
        },
        apns: {
          headers: {
            'apns-priority': '10',
          },
          payload: {
            aps: {
              alert: {
                title: dto.title,
                body: dto.body,
              },
              sound: dto.sound || 'default',
              badge: dto.badge,
            },
          },
        },
      };

      const response = await this.messaging.send(message);
      this.logger.log(`Push notification sent to topic ${topic}: ${response}`);
      return response;
    } catch (error) {
      this.handleError(error, topic);
      throw error;
    }
  }

  /**
   * Send data-only (silent) push notification
   */
  async sendDataOnly(
    token: string,
    data: Record<string, string>,
  ): Promise<string> {
    try {
      const message: admin.messaging.Message = {
        token,
        data: this.convertDataToString(data),
        android: {
          priority: 'high',
        },
        apns: {
          headers: {
            'apns-priority': '10',
            'apns-push-type': 'background',
          },
          payload: {
            aps: {
              'content-available': 1,
            },
          },
        },
      };

      const response = await this.messaging.send(message);
      this.logger.log(`Data-only push sent: ${response}`);
      return response;
    } catch (error) {
      this.handleError(error, token);
      throw error;
    }
  }

  /**
   * Validate FCM token
   */
  async validateToken(token: string): Promise<boolean> {
    try {
      // Try to send a test message (dry run)
      await this.messaging.send(
        {
          token,
          data: { test: 'true' },
        },
        true, // dry run
      );
      return true;
    } catch (error) {
      if (
        error.code === 'messaging/invalid-registration-token' ||
        error.code === 'messaging/registration-token-not-registered'
      ) {
        return false;
      }
      throw error;
    }
  }

  // Private helper methods

  private convertDataToString(
    data?: Record<string, any>,
  ): Record<string, string> {
    if (!data) return {};
    
    const result: Record<string, string> = {};
    for (const [key, value] of Object.entries(data)) {
      result[key] = typeof value === 'string' ? value : JSON.stringify(value);
    }
    return result;
  }

  private chunkArray<T>(array: T[], size: number): T[][] {
    const chunks: T[][] = [];
    for (let i = 0; i < array.length; i += size) {
      chunks.push(array.slice(i, i + size));
    }
    return chunks;
  }

  private aggregateBatchResults(
    tokens: string[],
    batchResponses: admin.messaging.BatchResponse[],
  ) {
    let successCount = 0;
    let failureCount = 0;
    const responses: Array<{
      token: string;
      success: boolean;
      messageId?: string;
      error?: { code: string; message: string };
    }> = [];

    let tokenIndex = 0;
    for (const batchResponse of batchResponses) {
      for (const response of batchResponse.responses) {
        const token = tokens[tokenIndex++];
        const isSuccess = response.success;
        
        if (isSuccess) {
          successCount++;
          responses.push({
            token,
            success: true,
            messageId: response.messageId,
          });
        } else {
          failureCount++;
          responses.push({
            token,
            success: false,
            error: {
              code: response.error?.code || 'unknown',
              message: response.error?.message || 'Unknown error',
            },
          });
        }
      }
    }

    return { successCount, failureCount, responses };
  }

  private handleError(error: any, identifier: string): void {
    const errorCode = error.code || 'unknown';
    
    switch (errorCode) {
      case 'messaging/invalid-registration-token':
        this.logger.warn(
          `Invalid or expired FCM token: ${identifier}`,
        );
        break;
      case 'messaging/registration-token-not-registered':
        this.logger.warn(
          `FCM token not registered (app uninstalled): ${identifier}`,
        );
        break;
      case 'messaging/invalid-argument':
        this.logger.error(
          `Invalid message format for ${identifier}: ${error.message}`,
        );
        break;
      case 'messaging/authentication-error':
        this.logger.error(
          `FCM authentication error: ${error.message}`,
        );
        break;
      default:
        this.logger.error(
          `Error sending push notification to ${identifier}: ${error.message}`,
        );
    }
  }
}
```

### 3.3. DTOs

**File:** `dto/send-push-notification.dto.ts`

```typescript
import { IsString, IsOptional, IsObject, IsNumber, IsEnum } from 'class-validator';
import { ApiProperty, ApiPropertyOptional } from '@nestjs/swagger';

export enum PushNotificationPriority {
  HIGH = 'high',
  NORMAL = 'normal',
}

export class SendPushNotificationDto {
  @ApiProperty({ description: 'Notification title' })
  @IsString()
  title: string;

  @ApiProperty({ description: 'Notification body' })
  @IsString()
  body: string;

  @ApiPropertyOptional({ description: 'Image URL for rich notification' })
  @IsString()
  @IsOptional()
  imageUrl?: string;

  @ApiPropertyOptional({ description: 'Custom data payload' })
  @IsObject()
  @IsOptional()
  data?: Record<string, any>;

  @ApiPropertyOptional({
    enum: PushNotificationPriority,
    default: PushNotificationPriority.HIGH,
  })
  @IsEnum(PushNotificationPriority)
  @IsOptional()
  priority?: PushNotificationPriority;

  @ApiPropertyOptional({ description: 'Android notification channel ID' })
  @IsString()
  @IsOptional()
  androidChannelId?: string;

  @ApiPropertyOptional({ description: 'Notification sound' })
  @IsString()
  @IsOptional()
  sound?: string;

  @ApiPropertyOptional({ description: 'Notification color (hex)' })
  @IsString()
  @IsOptional()
  color?: string;

  @ApiPropertyOptional({ description: 'Click action' })
  @IsString()
  @IsOptional()
  clickAction?: string;

  @ApiPropertyOptional({ description: 'iOS badge count' })
  @IsNumber()
  @IsOptional()
  badge?: number;

  @ApiPropertyOptional({ description: 'iOS notification category' })
  @IsString()
  @IsOptional()
  category?: string;

  @ApiPropertyOptional({ description: 'Android notification tag' })
  @IsString()
  @IsOptional()
  tag?: string;

  @ApiPropertyOptional({
    description: 'Time to live in milliseconds',
    default: 86400000, // 24 hours
  })
  @IsNumber()
  @IsOptional()
  ttl?: number;

  // Web Push specific fields
  @ApiPropertyOptional({ description: 'Icon URL for web push' })
  @IsString()
  @IsOptional()
  icon?: string;

  @ApiPropertyOptional({ description: 'Badge icon URL for web push' })
  @IsString()
  @IsOptional()
  badgeIcon?: string;

  @ApiPropertyOptional({ description: 'URL to open when notification clicked (web)' })
  @IsString()
  @IsOptional()
  webUrl?: string;

  @ApiPropertyOptional({
    description: 'Require user interaction to dismiss (web)',
    default: false,
  })
  @IsOptional()
  requireInteraction?: boolean;

  @ApiPropertyOptional({ description: 'Silent notification (web)', default: false })
  @IsOptional()
  silent?: boolean;
}
```

---

## 4. Frontend Implementation (Web Push)

### 4.1. Setup Firebase SDK (Frontend)

**Install:**
```bash
npm install firebase
```

**Initialize Firebase (frontend):**
```typescript
// firebase-config.ts
import { initializeApp } from 'firebase/app';
import { getMessaging, getToken, onMessage } from 'firebase/messaging';

const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT_ID.appspot.com',
  messagingSenderId: 'YOUR_SENDER_ID',
  appId: 'YOUR_APP_ID',
  // Web Push VAPID key (get from Firebase Console)
  vapidKey: 'YOUR_VAPID_KEY',
};

const app = initializeApp(firebaseConfig);
export const messaging = getMessaging(app);
```

### 4.2. Request Permission & Get Token

```typescript
// push-notification.service.ts (Frontend)
import { getToken, onMessage } from 'firebase/messaging';
import { messaging } from './firebase-config';

export class PushNotificationService {
  /**
   * Request permission and get FCM token
   */
  async requestPermissionAndGetToken(): Promise<string | null> {
    try {
      // Request permission
      const permission = await Notification.requestPermission();
      
      if (permission !== 'granted') {
        console.warn('Notification permission denied');
        return null;
      }

      // Get FCM token
      const token = await getToken(messaging, {
        vapidKey: 'YOUR_VAPID_KEY',
      });

      if (token) {
        console.log('FCM Token:', token);
        // Send token to backend
        await this.sendTokenToBackend(token);
        return token;
      } else {
        console.warn('No registration token available');
        return null;
      }
    } catch (error) {
      console.error('Error getting FCM token:', error);
      return null;
    }
  }

  /**
   * Send token to backend
   */
  private async sendTokenToBackend(token: string): Promise<void> {
    try {
      await fetch('/api/device-tokens', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          token,
          platform: 'web',
        }),
      });
    } catch (error) {
      console.error('Error sending token to backend:', error);
    }
  }

  /**
   * Listen for foreground messages
   */
  onMessageReceived(callback: (payload: any) => void): void {
    onMessage(messaging, (payload) => {
      console.log('Message received:', payload);
      callback(payload);
      // Show notification manually if needed
      this.showNotification(payload);
    });
  }

  /**
   * Show notification manually
   */
  private showNotification(payload: any): void {
    if ('Notification' in window && Notification.permission === 'granted') {
      const notification = new Notification(payload.notification.title, {
        body: payload.notification.body,
        icon: payload.notification.icon,
        badge: payload.notification.badge,
        image: payload.notification.image,
        tag: payload.data?.notificationId,
        data: payload.data,
      });

      notification.onclick = (event) => {
        event.preventDefault();
        window.open(payload.fcmOptions?.link || '/', '_blank');
        notification.close();
      };
    }
  }
}
```

### 4.3. Service Worker (firebase-messaging-sw.js)

**File:** `public/firebase-messaging-sw.js`

```javascript
// Import Firebase scripts
importScripts('https://www.gstatic.com/firebasejs/10.7.0/firebase-app-compat.js');
importScripts('https://www.gstatic.com/firebasejs/10.7.0/firebase-messaging-compat.js');

// Initialize Firebase
firebase.initializeApp({
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_PROJECT_ID.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT_ID.appspot.com',
  messagingSenderId: 'YOUR_SENDER_ID',
  appId: 'YOUR_APP_ID',
});

// Retrieve Firebase Messaging object
const messaging = firebase.messaging();

// Handle background messages
messaging.onBackgroundMessage((payload) => {
  console.log('[firebase-messaging-sw.js] Received background message:', payload);

  const notificationTitle = payload.notification.title;
  const notificationOptions = {
    body: payload.notification.body,
    icon: payload.notification.icon || '/icons/icon-192x192.png',
    badge: payload.notification.badge || '/icons/badge-72x72.png',
    image: payload.notification.image,
    tag: payload.data?.notificationId,
    data: payload.data,
    requireInteraction: false,
    silent: false,
  };

  return self.registration.showNotification(notificationTitle, notificationOptions);
});

// Handle notification click
self.addEventListener('notificationclick', (event) => {
  console.log('[firebase-messaging-sw.js] Notification click received.');

  event.notification.close();

  // Open app or specific URL
  const urlToOpen = event.notification.data?.url || event.data?.fcmOptions?.link || '/';
  
  event.waitUntil(
    clients.matchAll({ type: 'window', includeUncontrolled: true }).then((clientList) => {
      // Check if app is already open
      for (let i = 0; i < clientList.length; i++) {
        const client = clientList[i];
        if (client.url === urlToOpen && 'focus' in client) {
          return client.focus();
        }
      }
      // Open new window if app is not open
      if (clients.openWindow) {
        return clients.openWindow(urlToOpen);
      }
    })
  );
});
```

### 4.4. Register Service Worker (React)

```typescript
// App.tsx or main.tsx
import { useEffect } from 'react';

function App() {
  useEffect(() => {
    // Register service worker
    if ('serviceWorker' in navigator) {
      navigator.serviceWorker
        .register('/firebase-messaging-sw.js')
        .then((registration) => {
          console.log('Service Worker registered:', registration);
        })
        .catch((error) => {
          console.error('Service Worker registration failed:', error);
        });
    }

    // Request permission on mount
    const pushService = new PushNotificationService();
    pushService.requestPermissionAndGetToken();

    // Listen for foreground messages
    pushService.onMessageReceived((payload) => {
      console.log('Foreground message:', payload);
    });
  }, []);

  return <div>Your App</div>;
}
```

### 4.5. React Hook Example

```typescript
// usePushNotification.ts
import { useState, useEffect } from 'react';
import { PushNotificationService } from './push-notification.service';

export function usePushNotification() {
  const [token, setToken] = useState<string | null>(null);
  const [permission, setPermission] = useState<NotificationPermission>('default');
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const service = new PushNotificationService();

    // Check permission status
    if ('Notification' in window) {
      setPermission(Notification.permission);
    }

    // Request permission and get token
    service
      .requestPermissionAndGetToken()
      .then((fcmToken) => {
        setToken(fcmToken);
        setPermission(Notification.permission);
      })
      .catch((err) => {
        setError(err.message);
      });

    // Listen for messages
    service.onMessageReceived((payload) => {
      console.log('Push notification received:', payload);
      // Handle notification (e.g., update UI, show toast)
    });
  }, []);

  const requestPermission = async () => {
    const service = new PushNotificationService();
    const fcmToken = await service.requestPermissionAndGetToken();
    setToken(fcmToken);
    setPermission(Notification.permission);
  };

  return {
    token,
    permission,
    error,
    requestPermission,
    isSupported: 'Notification' in window && 'serviceWorker' in navigator,
  };
}
```

### 4.6. VAPID Key Setup

**Lấy VAPID Key từ Firebase Console:**
1. Firebase Console → Project Settings
2. Cloud Messaging tab
3. Web configuration → Generate key pair
4. Copy VAPID key và thêm vào frontend config

---

## 5. Best Practices

### 5.1. Web Push Specific Best Practices

1. **Service Worker:**
   - Phải đặt ở root (`/firebase-messaging-sw.js`)
   - Phải được served qua HTTPS (hoặc localhost)
   - Cache service worker để offline support

2. **User Experience:**
   - Request permission vào đúng thời điểm (sau user interaction)
   - Giải thích lợi ích trước khi request
   - Có nút "Enable Notifications" rõ ràng

3. **Notification Content:**
   - Title ngắn gọn (< 50 chars)
   - Body rõ ràng (< 120 chars)
   - Icon và image phải load được
   - Click action phải dẫn đến đúng page

4. **Browser Compatibility:**
   - Check support trước khi request
   - Fallback cho browsers không support
   - Safari iOS cần add to home screen

### 5.2. Error Handling

**Các loại lỗi cần xử lý:**

1. **Invalid Token** (`messaging/invalid-registration-token`)
   - Token không hợp lệ hoặc đã hết hạn
   - **Action:** Xóa token khỏi database

2. **Token Not Registered** (`messaging/registration-token-not-registered`)
   - App đã bị gỡ cài đặt
   - **Action:** Xóa token khỏi database

3. **Invalid Argument** (`messaging/invalid-argument`)
   - Message format không đúng
   - **Action:** Log error và không retry

4. **Authentication Error** (`messaging/authentication-error`)
   - Lỗi xác thực Firebase
   - **Action:** Check Firebase credentials

### 5.3. Retry Strategy

**Không cần implement retry manual:**
- FCM tự động retry cho các lỗi tạm thời
- Chỉ cần handle các lỗi permanent (invalid token, etc.)

**Nếu cần retry logic tùy chỉnh:**
- Sử dụng queue system (Bull, BullMQ)
- Implement exponential backoff
- Max retry attempts: 3-5 lần

### 5.4. Token Management

**Lưu trữ FCM tokens:**
- Tạo bảng `DeviceToken` trong database
- Link với `User` table
- Validate tokens định kỳ
- Clean up invalid tokens

**Schema đề xuất:**
```prisma
model DeviceToken {
  id        String   @id @default(uuid())
  userId    Int
  token     String   @unique
  platform  String   // 'ios' | 'android' | 'web'
  deviceId  String?  // Optional device identifier
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  user      User     @relation(fields: [userId], references: [id])
  
  @@index([userId])
  @@index([token])
}
```

### 5.5. Batch Sending

**Khi nào dùng batch:**
- Gửi notification cho nhiều users (> 10)
- Broadcast notifications
- Scheduled notifications

**Best practices:**
- Max 500 messages per batch
- Split lớn hơn 500 thành nhiều batches
- Process batches sequentially hoặc với concurrency limit

### 5.6. Topic-based Notifications

**Use cases:**
- Thông báo cho tất cả phụ huynh
- Thông báo theo route/bus
- Thông báo theo khu vực

**Implementation:**
```typescript
// Subscribe device to topic
await admin.messaging().subscribeToTopic([token], 'route-123');

// Send to topic
await pushNotificationService.sendToTopic('route-123', {
  title: 'Xe buýt đã đến',
  body: 'Xe buýt route 123 đã đến điểm đón',
});
```

### 5.7. Data vs Notification Messages

**Notification Messages:**
- Hiển thị notification trên device
- Dùng cho user-facing notifications
- Auto-display bởi OS

**Data-only Messages:**
- Silent push
- Dùng cho background sync
- App phải handle trong background handler

---

## 6. Integration với NotificationService Hiện Tại

### 5.1. Update NotificationService

```typescript
// notification.service.ts
import { PushNotificationService } from '../push-notification/push-notification.service';

@Injectable()
export class NotificationService {
  constructor(
    private readonly notificationRepository: NotificationRepository,
    private readonly pushNotificationService: PushNotificationService, // NEW
  ) {}

  async create(
    createNotificationDto: CreateNotificationDto,
  ): Promise<NotificationResponseDto> {
    // 1. Save notification to database
    const notification = await this.notificationRepository.create({
      // ... existing code
    });

    // 2. Send push notification if receiver has device token
    if (createNotificationDto.sendPush) {
      const receiver = await this.getUserWithDeviceTokens(
        createNotificationDto.receiverId,
      );
      
      if (receiver?.deviceTokens?.length > 0) {
        const tokens = receiver.deviceTokens.map((dt) => dt.token);
        
        await this.pushNotificationService.sendToMultipleDevices(tokens, {
          title: createNotificationDto.title || 'Thông báo mới',
          body: createNotificationDto.content,
          data: {
            notificationId: notification.id.toString(),
            type: createNotificationDto.type,
          },
        });
      }
    }

    return NotificationResponseDto.fromNotification(notification);
  }
}
```

### 5.2. Update CreateNotificationDto

```typescript
export class CreateNotificationDto {
  // ... existing fields
  
  @ApiPropertyOptional({ description: 'Send push notification' })
  @IsBoolean()
  @IsOptional()
  sendPush?: boolean;

  @ApiPropertyOptional({ description: 'Push notification title' })
  @IsString()
  @IsOptional()
  title?: string;
}
```

---

## 7. Environment Variables

**File:** `.env`

```env
# Firebase Configuration
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
```

**Lưu ý:**
- `FIREBASE_PRIVATE_KEY` cần giữ nguyên format với `\n`
- Hoặc replace `\\n` thành `\n` trong code (như đã làm ở trên)

---

## 8. Testing

### 7.1. Unit Tests

```typescript
describe('PushNotificationService', () => {
  let service: PushNotificationService;
  let firebaseAdmin: jest.Mocked<typeof admin>;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        PushNotificationService,
        {
          provide: 'FIREBASE_ADMIN',
          useValue: {
            messaging: jest.fn().mockReturnValue({
              send: jest.fn(),
              sendEach: jest.fn(),
            }),
          },
        },
        ConfigService,
      ],
    }).compile();

    service = module.get<PushNotificationService>(PushNotificationService);
  });

  it('should send notification to device', async () => {
    // Test implementation
  });
});
```

### 7.2. Integration Tests

- Test với Firebase test project
- Test token validation
- Test error handling

---

## 9. Monitoring & Logging

### 8.1. Metrics to Track

- Success rate
- Failure rate by error type
- Average delivery time
- Token invalidation rate

### 8.2. Logging

- Log all send attempts
- Log errors with context
- Log token validation results

---

## 10. Security Considerations

1. **Firebase Credentials:**
   - Never commit credentials to git
   - Use environment variables
   - Rotate credentials periodically

2. **Token Storage:**
   - Encrypt tokens in database
   - Validate tokens before sending
   - Clean up invalid tokens

3. **Rate Limiting:**
   - Implement rate limiting per user
   - Prevent spam notifications

---

## 11. Performance Optimization

1. **Batch Processing:**
   - Use batch sending for multiple recipients
   - Process in background jobs

2. **Caching:**
   - Cache device tokens
   - Cache Firebase admin instance

3. **Async Processing:**
   - Use queue system for non-critical notifications
   - Don't block main request flow

---

## 12. Tài Liệu Tham Khảo

### Official Documentation
- [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
- [Firebase Admin Node.js SDK](https://firebase.google.com/docs/admin/setup)
- [Context7: Firebase Admin Node.js](https://context7.com/firebase/firebase-admin-node)

### Code Examples
- Context7 Library: `/firebase/firebase-admin-node`
- Code Snippets: 237 examples available

### Best Practices
- [FCM Best Practices](https://firebase.google.com/docs/cloud-messaging/concept-options)
- [NestJS Best Practices](https://docs.nestjs.com/)

### Web Push Resources
- [Firebase Web Push Setup](https://firebase.google.com/docs/cloud-messaging/js/client)
- [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- [Web Push Protocol](https://web.dev/push-notifications-overview/)
- [Browser Support](https://caniuse.com/push-api)

---

## 13. Kế Hoạch Triển Khai

### Phase 1: Setup & Basic Implementation
1. ✅ Install `firebase-admin`
2. ✅ Setup Firebase project
3. ✅ Create `PushNotificationModule`
4. ✅ Create `PushNotificationService`
5. ✅ Create DTOs
6. ✅ Add Web Push support (webpush config)

### Phase 2: Backend Integration
1. ✅ Integrate với `NotificationService`
2. ✅ Add device token management
3. ✅ Update database schema
4. ✅ Add platform detection (web/android/ios)

### Phase 3: Frontend Implementation (Web Push)
1. ⏳ Install Firebase SDK (frontend)
2. ⏳ Create Service Worker
3. ⏳ Request permission & get token
4. ⏳ Send token to backend
5. ⏳ Handle foreground/background messages
6. ⏳ Create React hooks/components

### Phase 4: Advanced Features
1. ⏳ Topic-based notifications
2. ⏳ Batch sending optimization
3. ⏳ Background job processing
4. ⏳ Analytics & monitoring
5. ⏳ Notification preferences UI

### Phase 5: Testing & Optimization
1. ⏳ Unit tests (backend)
2. ⏳ Integration tests
3. ⏳ E2E tests (web push)
4. ⏳ Performance optimization
5. ⏳ Error handling refinement
6. ⏳ Browser compatibility testing

---

## 14. Kết Luận

Firebase Cloud Messaging (FCM) là lựa chọn tốt nhất cho push notifications trong NestJS backend vì:

1. **Miễn phí hoàn toàn** - Không có giới hạn
2. **Reliable** - Tự động retry và error handling
3. **Scalable** - Hỗ trợ batch sending và topics
4. **Well-documented** - Tài liệu đầy đủ và examples
5. **Cross-platform** - Hỗ trợ Android, iOS, **và Web Push**

### Web Push Notifications - Câu Trả Lời

**Có, hoàn toàn có thể dùng push notification cho ứng dụng web!**

FCM hỗ trợ đầy đủ Web Push Notifications với:
- ✅ Hoạt động ngay cả khi tab đóng (nhờ Service Worker)
- ✅ Hỗ trợ hầu hết browsers hiện đại
- ✅ Cùng backend code (chỉ khác `webpush` config)
- ✅ Rich notifications (icon, image, badge)
- ✅ Click actions để mở URL cụ thể

**Requirements:**
- Service Worker (bắt buộc)
- HTTPS (hoặc localhost)
- User permission
- VAPID key từ Firebase

**Implementation pattern đề xuất:**
- Backend: Tách biệt `PushNotificationService` khỏi `NotificationService`
- Backend: Sử dụng dependency injection của NestJS
- Backend: Implement proper error handling và logging
- Backend: Sử dụng batch sending cho performance
- Backend: Quản lý device tokens trong database (bao gồm platform: 'web')
- Frontend: Service Worker để handle background messages
- Frontend: Request permission vào đúng thời điểm
- Frontend: React hooks/components để quản lý push notifications

---

**Người tạo:** AI Assistant  
**Ngày:** 2025-01-27  
**Nguồn tham khảo:**
- Tavily Search: NestJS push notification best practices
- Context7: Firebase Admin Node.js SDK documentation
- Firebase Official Documentation
- Existing codebase analysis

