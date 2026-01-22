GIAI ĐOẠN 3: THIẾT KẾ CƠ SỞ DỮ LIỆU VÀ GIAO DIỆN

Đồ án: Ứng Dụng Quản Lý Danh Bạ  
Công nghệ: Flutter + Dart + Firebase Firestore  


 1. THIẾT KẾ CƠ SỞ DỮ LIỆU

 1.1. Tổng Quan Firestore Database

Firebase Firestore là cơ sở dữ liệu NoSQL, document-oriented, hỗ trợ real-time synchronization. Dữ liệu được tổ chức theo collections và documents.

Collections chính:
- `users` - Thông tin người dùng
- `contacts` - Danh bạ (mỗi document thuộc về một user)

 1.2. Chi Tiết Schema

 Collection: `users`

Path: `/users/{userId}`

| Field | Type | Required | Description | Example |
|-|||-|-|
| `uid` | string | Yes | User ID (trùng với document ID) | "abc123xyz" |
| `email` | string | Yes | Email đăng ký | "user@example.com" |
| `displayName` | string | No | Tên hiển thị | "Nguyễn Văn A" |
| `createdAt` | timestamp | Yes | Thời gian tạo tài khoản | 2026-01-20T10:30:00Z |
| `lastLogin` | timestamp | Yes | Lần đăng nhập cuối | 2026-01-22T14:15:00Z |
| `photoURL` | string | No | URL ảnh đại diện | "https://..." |
Data Example:
```json
{
  "uid": "FqM7xK2pNbT8uZwQaR1v",
  "email": "nguyenvana@example.com",
  "displayName": "Nguyễn Văn A",
  "createdAt": "2026-01-20T10:30:00.000Z",
  "lastLogin": "2026-01-22T14:15:00.000Z",
  "photoURL": null
}
```




 Collection: `contacts`

Path: `/contacts/{contactId}`

| Field | Type | Required | Indexed | Description | Validation |
|-|||-|-||
| `ownerId` | string | Yes |  | UID của người sở hữu | Must match auth.uid |
| `name` | string | Yes | No | Tên danh bạ | 1-100 ký tự, không rỗng |
| `name_lowercase` | string | Yes |  | Tên viết thường (để search) | Auto-generated |
| `phone` | string | No | No | Số điện thoại | Regex validation |
| `email` | string | No | No | Địa chỉ email | Email format |
| `note` | string | No | No | Ghi chú | 0-500 ký tự |
| `tags` | array<string> | No |  | Danh sách nhãn | Mỗi tag: 1-30 ký tự |
| `favorite` | boolean | Yes |  | Trạng thái yêu thích | Default: false |
| `createdAt` | timestamp | Yes | No | Thời gian tạo | Auto-set on create |
| `updatedAt` | timestamp | Yes | No | Thời gian cập nhật cuối | Auto-update |

Data Example:
```json
{
  "ownerId": "FqM7xK2pNbT8uZwQaR1v",
  "name": "Nguyễn Thị B",
  "name_lowercase": "nguyễn thị b",
  "phone": "+84912345678",
  "email": "nguyenthib@example.com",
  "note": "Đồng nghiệp phòng Marketing",
  "tags": ["Công việc", "Marketing"],
  "favorite": true,
  "createdAt": "2026-01-21T09:00:00.000Z",
  "updatedAt": "2026-01-22T11:30:00.000Z"
}
```















 1.3. Firestore Indexes

Để query hiệu quả, chúng ta cần tạo composite indexes:

File: `firestore.indexes.json`

```json
{
  "indexes": [
    {
      "collectionGroup": "contacts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "ownerId", "order": "ASCENDING" },
        { "fieldPath": "name_lowercase", "order": "ASCENDING" }
      ]
    },
    {
      "collectionGroup": "contacts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "ownerId", "order": "ASCENDING" },
        { "fieldPath": "favorite", "order": "ASCENDING" },
        { "fieldPath": "name_lowercase", "order": "ASCENDING" }
      ]
    },
    {
      "collectionGroup": "contacts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "ownerId", "order": "ASCENDING" },
        { "fieldPath": "tags", "arrayConfig": "CONTAINS" },
        { "fieldPath": "name_lowercase", "order": "ASCENDING" }
      ]
    },
    {
      "collectionGroup": "contacts",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "ownerId", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    }
  ],
  "fieldOverrides": []
}
```

Giải thích các indexes:

1. Index 1: `ownerId + name_lowercase`
   - Sử dụng cho: Lấy danh sách danh bạ sắp xếp theo tên
   - Query: `where('ownerId', '==', uid).orderBy('name_lowercase')`

2. Index 2: `ownerId + favorite + name_lowercase`
   - Sử dụng cho: Lọc danh bạ yêu thích
   - Query: `where('ownerId', '==', uid).where('favorite', '==', true).orderBy('name_lowercase')`

3. Index 3: `ownerId + tags (array-contains) + name_lowercase`
   - Sử dụng cho: Lọc theo nhãn
   - Query: `where('ownerId', '==', uid).where('tags', 'array-contains', tag).orderBy('name_lowercase')`

4. Index 4: `ownerId + createdAt`
   - Sử dụng cho: Sắp xếp theo ngày tạo (mới nhất)
   - Query: `where('ownerId', '==', uid).orderBy('createdAt', 'desc')`

 1.4. Firestore Security Rules

File: `firestore.rules`

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper functions
    function isSignedIn() {
      return request.auth != null;
    }
    
    function isOwner(ownerId) {
      return request.auth.uid == ownerId;
    }
    
    // Users collection
    match /users/{userId} {
      // Chỉ user mới đọc/ghi được document của chính mình
      allow read, write: if isSignedIn() && isOwner(userId);
      
      // Cho phép tạo document khi đăng ký
      allow create: if isSignedIn() && request.auth.uid == userId;
    }
    
    // Contacts collection
    match /contacts/{contactId} {
      
      // Đọc: Chỉ owner mới đọc được
      allow read: if isSignedIn() && 
                     resource.data.ownerId == request.auth.uid;
      
      // Tạo: Phải là user đã xác thực và ownerId phải là uid của mình
      allow create: if isSignedIn() && 
                       request.resource.data.ownerId == request.auth.uid &&
                       // Validate schema
                       request.resource.data.keys().hasAll(['name', 'ownerId', 'createdAt', 'updatedAt']) &&
                       // Validate data types
                       request.resource.data.name is string &&
                       request.resource.data.name.size() > 0 &&
                       request.resource.data.name.size() <= 100 &&
                       request.resource.data.ownerId is string &&
                       request.resource.data.createdAt is timestamp &&
                       request.resource.data.updatedAt is timestamp &&
                       // Validate optional fields
                       (!request.resource.data.keys().hasAny(['email']) || request.resource.data.email is string) &&
                       (!request.resource.data.keys().hasAny(['phone']) || request.resource.data.phone is string) &&
                       (!request.resource.data.keys().hasAny(['note']) || request.resource.data.note is string) &&
                       (!request.resource.data.keys().hasAny(['tags']) || request.resource.data.tags is list) &&
                       request.resource.data.favorite is bool &&
                       // Validate name_lowercase matches name
                       request.resource.data.name_lowercase == request.resource.data.name.lower();
      
      // Cập nhật: Chỉ owner, không được sửa ownerId và createdAt
      allow update: if isSignedIn() &&
                       resource.data.ownerId == request.auth.uid &&
                       request.resource.data.ownerId == resource.data.ownerId &&
                       request.resource.data.createdAt == resource.data.createdAt &&
                       request.resource.data.name is string &&
                       request.resource.data.name.size() > 0 &&
                       request.resource.data.updatedAt is timestamp;
      
      // Xóa: Chỉ owner
      allow delete: if isSignedIn() && 
                       resource.data.ownerId == request.auth.uid;
    }
  }
}
```

Giải thích Security Rules:

-  Authentication Required: Tất cả operations đều yêu cầu đăng nhập
-  Owner-based Access: Chỉ owner mới CRUD được danh bạ của mình
-  Schema Validation: Validate tất cả các trường bắt buộc và kiểu dữ liệu
-  Immutable Fields: `ownerId` và `createdAt` không thể sửa sau khi tạo
-  Data Integrity: `name_lowercase` phải khớp với `name.toLowerCase()`

 1.5. Sơ Đồ ER (Entity Relationship)



Quan hệ:
- User (1) - (n) Contact: One-to-Many
  - Một user có thể có nhiều contacts
  - Một contact chỉ thuộc về một user
  - Relationship: `ownerId` foreign key từ Contact → `uid` trong User



 1.6. Data Dictionary

 Table: users

| Column | Data Type | Constraints | Description |
||-|-|-|
| uid | STRING | PRIMARY KEY, NOT NULL | User unique identifier (Firebase Auth UID) |
| email | STRING | UNIQUE, NOT NULL | Email address for login |
| displayName | STRING | NULLABLE | User's display name |
| createdAt | TIMESTAMP | NOT NULL | Account creation timestamp |
| lastLogin | TIMESTAMP | NOT NULL | Last login timestamp |
| photoURL | STRING | NULLABLE | Profile photo URL |

 Table: contacts

| Column | Data Type | Constraints | Description |
||-|-|-|
| contactId | STRING | PRIMARY KEY, NOT NULL | Auto-generated document ID |
| ownerId | STRING | FOREIGN KEY (users.uid), NOT NULL, INDEXED | Owner user ID |
| name | STRING | NOT NULL, LENGTH(1-100) | Contact name |
| name_lowercase | STRING | NOT NULL, INDEXED | Lowercase name for search |
| phone | STRING | NULLABLE | Phone number |
| email | STRING | NULLABLE | Email address |
| note | STRING | NULLABLE, LENGTH(0-500) | Additional notes |
| tags | ARRAY<STRING> | NULLABLE, INDEXED | Tags for categorization |
| favorite | BOOLEAN | NOT NULL, DEFAULT FALSE, INDEXED | Favorite status |
| createdAt | TIMESTAMP | NOT NULL | Creation timestamp |
| updatedAt | TIMESTAMP | NOT NULL | Last update timestamp |








 2. THIẾT KẾ KIẾN TRÚC ỨNG DỤNG



 2.2. Clean Architecture - Phân Lớp

Ứng dụng được tổ chức theo Clean Architecture với 3 lớp chính:

 1. Presentation Layer (UI + State Management)

Nhiệm vụ:
- Hiển thị UI cho người dùng
- Xử lý user interactions (tap, swipe, input)
- Quản lý trạng thái UI
- Gọi use cases từ Domain layer

Components:
- Pages/Screens: Các màn hình chính
- Widgets: Reusable UI components
- Providers/Notifiers: State management (Provider hoặc Riverpod)

 2. Domain Layer (Business Logic)

Nhiệm vụ:
- Chứa business logic thuần túy
- Định nghĩa entities và use cases
- Độc lập với framework và external dependencies

Components:
- Entities: Data models (User, Contact)
- Use Cases: Business operations (CreateContact, DeleteContact)
- Repository Interfaces: Abstract contracts

 3. Data Layer (Data Access)

Nhiệm vụ:
- Implement repository interfaces
- Gọi Firebase APIs
- Chuyển đổi dữ liệu giữa Firestore documents và entities

Components:
- Repository Implementations: Concrete repositories
- Data Sources: Firebase wrappers
- DTOs/Mappers: Data Transfer Objects và converters







 2.3. Cấu Trúc Thư Mục Chi Tiết

```
lib/
├── core/
│   ├── constants/
│   │   ├── app_constants.dart        #App-wide constants
│   │   ├── firebase_constants.dart   #Firebase collection names
│   │   └── route_constants.dart      #Route names
│   ├── theme/
│   │   ├── app_theme.dart            #Light/Dark theme
│   │   ├── app_colors.dart          # Color palette
│   │   └── app_text_styles.dart      #Typography
│   ├── utils/
│   │   ├── validators.dart          # Input validation
│   │   ├── date_formatter.dart       #Date/time utilities
│   │   └── string_utils.dart         #String helpers
│   ├── errors/
│   │   ├── failures.dart             #Custom error types
│   │   └── exceptions.dart           #Custom exceptions
│   └── widgets/
│       ├── loading_widget.dart       #Reusable loading spinner
│       ├── error_widget.dart         #Error display
│       └── custom_button.dart        #Styled buttons
│
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── models/
│   │   │   │   └── user_model.dart
│   │   │   ├── datasources/
│   │   │   │   └── auth_remote_datasource.dart
│   │   │   └── repositories/
│   │   │       └── auth_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   │   └── user.dart
│   │   │   ├── repositories/
│   │   │   │   └── auth_repository.dart
│   │   │   └── usecases/
│   │   │       ├── login_user.dart
│   │   │       ├── register_user.dart
│   │   │       └── logout_user.dart
│   │   └── presentation/
│   │       ├── pages/
│   │       │   ├── login_page.dart
│   │       │   ├── register_page.dart
│   │       │   └── forgot_password_page.dart
│   │       ├── widgets/
│   │       │   ├── login_form.dart
│   │       │   └── auth_text_field.dart
│   │       └── providers/
│   │           └── auth_provider.dart
│   │
│   └── contacts/
│       ├── data/
│       │   ├── models/
│       │   │   └── contact_model.dart
│       │   ├── datasources/
│       │   │   └── contact_remote_datasource.dart
│       │   └── repositories/
│       │       └── contact_repository_impl.dart
│       ├── domain/
│       │   ├── entities/
│       │   │   └── contact.dart
│       │   ├── repositories/
│       │   │   └── contact_repository.dart
│       │   └── usecases/
│       │       ├── create_contact.dart
│       │       ├── get_contacts.dart
│       │       ├── update_contact.dart
│       │       ├── delete_contact.dart
│       │       ├── search_contacts.dart
│       │       └── toggle_favorite.dart
│       └── presentation/
│           ├── pages/
│           │   ├── contact_list_page.dart
│           │   ├── contact_detail_page.dart
│           │   ├── add_contact_page.dart
│           │   └── edit_contact_page.dart
│           ├── widgets/
│           │   ├── contact_card.dart
│           │   ├── contact_form.dart
│           │   ├── search_bar.dart
│           │   └── tag_chip.dart
│           └── providers/
│               └── contact_provider.dart
│
└── main.dart
```

 2.4. Dependency Flow



Quy tắc:
-  Presentation và Data phụ thuộc vào Domain
-  Domain không phụ thuộc vào Presentation hay Data
-  Presentation và Data không gọi trực tiếp lẫn nhau

 2.5. State Management với Provider

Lý do chọn Provider:
-  Official Flutter package
-  Đơn giản, dễ học
-  Tích hợp tốt với Flutter
-  Performance tốt

Example: ContactProvider

```dart
class ContactProvider with ChangeNotifier {
  final GetContactsUseCase _getContactsUseCase;
  final CreateContactUseCase _createContactUseCase;
  
  List<Contact> _contacts = [];
  bool _isLoading = false;
  String? _error;
  
  List<Contact> get contacts => _contacts;
  bool get isLoading => _isLoading;
  String? get error => _error;
  
  Future<void> loadContacts() async {
    _isLoading = true;
    notifyListeners();
    
    final result = await _getContactsUseCase();
    result.fold(
      (failure) => _error = failure.message,
      (contacts) => _contacts = contacts,
    );
    
    _isLoading = false;
    notifyListeners();
  }
  
  Future<void> createContact(Contact contact) async {
    await _createContactUseCase(contact);
    await loadContacts(); // Refresh list
  }
}
```

-

 3. THIẾT KẾ GIAO DIỆN UI/UX

 3.1. Design System

 3.1.1. Color Palette

Primary Colors:
```
Primary (Blue): 2196F3
Primary Dark: 1976D2
Primary Light: 64B5F6
```

Secondary Colors:
```
Secondary (Green): 4CAF50
Secondary Dark: 388E3C
Secondary Light: 81C784
```

Accent Colors:
```
Accent (Orange): FF9800
Accent Dark: F57C00
Accent Light: FFB74D
```

Neutral Colors:
```
Background: FAFAFA (Light mode), 121212 (Dark mode)
Surface: FFFFFF (Light), 1E1E1E (Dark)
Error: F44336
Success: 4CAF50
Warning: FFC107
Info: 2196F3
```

Text Colors:
```
Text Primary: 212121 (Light), FFFFFF (Dark)
Text Secondary: 757575 (Light), B0B0B0 (Dark)
Divider: E0E0E0 (Light), 424242 (Dark)
```

 3.1.2. Typography

Font Family: Roboto (Material Design default)

| Style | Font Weight | Size | Line Height | Usage |
|-|-||-|-|
| H1 | Bold (700) | 32sp | 40sp | Page titles |
| H2 | Semi-Bold (600) | 24sp | 32sp | Section headers |
| H3 | Semi-Bold (600) | 20sp | 28sp | Card headers |
| Body1 | Regular (400) | 16sp | 24sp | Main content |
| Body2 | Regular (400) | 14sp | 20sp | Secondary content |
| Caption | Regular (400) | 12sp | 16sp | Helper text |
| Button | Medium (500) | 14sp | 16sp | Buttons |

 3.1.3. Spacing (8dp Grid System)

```
Extra Small (XS): 4dp
Small (S): 8dp
Medium (M): 16dp
Large (L): 24dp
Extra Large (XL): 32dp
```

 3.1.4. Elevation / Shadows

```
Level 0: No shadow (flat)
Level 1: 2dp - Cards at rest
Level 2: 4dp - Cards raised
Level 3: 8dp - Floating Action Button
Level 4: 16dp - Modal dialogs
```

 3.1.5. Border Radius

```
Small: 4dp - Chips, small buttons
Medium: 8dp - Cards, input fields
Large: 16dp - Large cards, modals
Full: 999dp - Pills, avatars
```

 3.2. Wireframes

 3.2.1. Wireframe - Login Screen

```
┌─────────────────────────────┐
│      [App Logo/Icon]        │
│                             │
│   Quản Lý Danh Bạ          │
│                             │
│  ┌───────────────────────┐  │
│  │  Email              ⌄ │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Mật khẩu           👁 │  │
│  └───────────────────────┘  │
│                             │
│  [ Quên mật khẩu? ]        │
│                             │
│  ┌───────────────────────┐  │
│  │   ĐĂNG NHẬP           │  │
│  └───────────────────────┘  │
│                             │
│  Chưa có tài khoản?        │
│  [ Đăng ký ngay ]          │
└─────────────────────────────┘
```

 3.2.2. Wireframe - Register Screen

```
┌─────────────────────────────┐
│  ←  Đăng ký tài khoản       │
├─────────────────────────────┤
│                             │
│  ┌───────────────────────┐  │
│  │  Email              ⌄ │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Mật khẩu           👁 │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Xác nhận mật khẩu  👁 │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │   ĐĂNG KÝ             │  │
│  └───────────────────────┘  │
│                             │
│  Đã có tài khoản?          │
│  [ Đăng nhập ]             │
└─────────────────────────────┘
```

 3.2.3. Wireframe - Contact List Screen

```
┌─────────────────────────────┐
│  Danh Bạ          👤 ⚙     │
├─────────────────────────────┤
│  ┌───────────────────────┐  │
│  │ 🔍 Tìm kiếm...        │  │
│  └───────────────────────┘  │
│                             │
│  [Tất cả] [❤️ Yêu thích]   │
│  [Gia đình] [Bạn bè]     │
│                             │
│  ┌──────────────────────┐   │
│  │ [A] Nguyễn Văn A     │   │
│  │     +84912345678  ⭐ │   │
│  │     Công việc       │   │
│  └──────────────────────┘   │
│                             │
│  ┌──────────────────────┐   │
│  │ [B] Trần Thị B       │   │
│  │     +84987654321     │   │
│  │     Gia đình      ⭐│   │
│  └──────────────────────┘   │
│                             │
│  ┌──────────────────────┐   │
│  │ [C] Lê Văn C         │   │
│  │     +84901234567     │   │
│  │     Bạn bè          │   │
│  └──────────────────────┘   │
│                             │
│                         [+] │ <- FAB
└─────────────────────────────┘
```

Giải thích:
- Header: Tiêu đề + icon profile + settings
- Search Bar: Tìm kiếm real-time
- Filter Chips: Lọ nhanh theo yêu thích/tags
- Contact Cards: Hiển thị avatar (chữ cái đầu), tên, SĐT, tags, icon yêu thích
- FAB (+): Floating Action Button để thêm danh bạ mới

 3.2.4. Wireframe - Contact Detail Screen

```
┌─────────────────────────────┐
│  ←  Chi tiết        ✏️ 🗑   │
├─────────────────────────────┤
│                             │
│        ┌─────────┐          │
│        │   [A]   │          │
│        │ Avatar  │          │
│        └─────────┘          │
│                             │
│     Nguyễn Văn A         ⭐ │
│                             │
│  ┌───────────────────────┐  │
│  │ 📞 +84912345678       │  │
│  │    [Gọi] [Nhắn tin]   │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │ ✉️  email@example.com │  │
│  │    [Gửi email]        │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │ 📝 Ghi chú             │  │
│  │    Đồng nghiệp phòng  │  │
│  │    IT, rất thân thiện │  │
│  └───────────────────────┘  │
│                             │
│  Tags:                     │
│  [Công việc] [IT]        │
│                            │
│  Tạo: 20/01/2026          │
│  Cập nhật: 22/01/2026     │
└─────────────────────────────┘
```

 3.2.5. Wireframe - Add/Edit Contact Screen

```
┌─────────────────────────────┐
│  ←  Thêm danh bạ      [Lưu] │
├─────────────────────────────┤
│                             │
│  ┌───────────────────────┐  │
│  │  Tên *                │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Số điện thoại        │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Email                │  │
│  └───────────────────────┘  │
│                             │
│  ┌───────────────────────┐  │
│  │  Ghi chú              │  │
│  │                       │  │
│  │                       │  │
│  └───────────────────────┘  │
│                             │
│  Nhãn:                     │
│  [Gia đình] [Công việc] │
│  [+ Thêm nhãn]             │
│                             │
│  ☐ Đánh dấu yêu thích      │
│                             │
└─────────────────────────────┘
```

 3.3. Mockups (High-Fidelity)

_Lưu ý: Mockups chi tiết nên được tạo bằng Figma/Adobe XD với đầy đủ màu sắc, typography, và spacing theo design system._

Đề xuất công cụ:
- Figma (khuyến nghị) - Free, collaborative, web-based
- Adobe XD - Professional tool
- Sketch - macOS only

Nội dung cần thiết kế trong Figma:

1. UI Kit Components:
   - Buttons (Primary, Secondary, Outlined, Text)
   - Input Fields (Text, Email, Phone, Password)
   - Cards (Contact Card, Empty State)
   - Chips (Tags, Filter chips)
   - Icons (Material Icons)
   - Avatar placeholders
   - Loading states (Skeleton, Spinner)
   - Snackbars / Toasts
   - Dialogs (Confirmation, Alert)

2. Screens (Light Mode + Dark Mode):
   - Splash Screen
   - Login Screen
   - Register Screen
   - Forgot Password Screen
   - Contact List Screen (Empty, With data, Filtered)
   - Contact Detail Screen
   - Add Contact Screen
   - Edit Contact Screen
   - Search Screen
   - Settings Screen

3. Interactions / Prototype:
   - Login flow: Login → Main screen
   - Add contact flow: FAB → Form → Success → List updates
   - Delete flow: Swipe → Confirm → Delete
   - Search: Type → Results update

-

 4. THIẾT KẾ NAVIGATION

 4.1. Navigation Flow

```mermaid
graph TD
    Splash[Splash Screen] > CheckAuth{Authenticated?}
    CheckAuth >|No| Login[Login Screen]
    CheckAuth >|Yes| Main[Contact List Screen]
    
    Login >|Register| Register[Register Screen]
    Login >|Forgot| Forgot[Forgot Password]
    Register >|Success| Main
    Login >|Success| Main
    
    Main >|Click contact| Detail[Contact Detail]
    Main >|FAB +| Add[Add Contact]
    Main >|Search| Search[Search Screen]
    Main >|Profile| Profile[Profile Screen]
    Main >|Settings| Settings[Settings Screen]
    
    Detail >|Edit| Edit[Edit Contact]
    Add >|Save| Main
    Edit >|Save| Detail
```

 4.2. Routes trong Flutter

File: `lib/core/constants/route_constants.dart`

```dart
class RouteConstants {
  static const String splash = '/';
  static const String login = '/login';
  static const String register = '/register';
  static const String forgotPassword = '/forgot-password';
  static const String contactList = '/contacts';
  static const String contactDetail = '/contacts/:id';
  static const String addContact = '/contacts/add';
  static const String editContact = '/contacts/:id/edit';
  static const String profile = '/profile';
  static const String settings = '/settings';
}
```

File: `lib/main.dart` (routing setup với go_router)

```dart
final router = GoRouter(
  initialLocation: RouteConstants.splash,
  routes: [
    GoRoute(
      path: RouteConstants.splash,
      builder: (context, state) => SplashScreen(),
    ),
    GoRoute(
      path: RouteConstants.login,
      builder: (context, state) => LoginPage(),
    ),
    GoRoute(
      path: RouteConstants.contactList,
      builder: (context, state) => ContactListPage(),
    ),
    GoRoute(
      path: RouteConstants.contactDetail,
      builder: (context, state) {
        final id = state.params['id']!;
        return ContactDetailPage(contactId: id);
      },
    ),
    // ... more routes
  ],
);
```

-

 5. PHỤ LỤC

 5.1. Checklist Deliverables Giai Đoạn 3

- [x] Tài liệu thiết kế CSDL Firestore (schema, indexes, security rules)
- [x] Sơ đồ ER
- [x] Data Dictionary đầy đủ
- [x] Sơ đồ kiến trúc tổng thể
- [x] Cấu trúc thư mục Chi Clean Architecture
- [x] Design System (colors, typography, spacing)
- [x] Wireframes tất cả màn hình chính
- [ ] Mockups high-fidelity (Figma/Adobe XD)
- [ ] Prototype tương tác
- [x] Sơ đồ Navigation Flow
- [x] Tài liệu tổng hợp

 5.2. Hướng Dẫn Sử Dụng Figma

Bước 1: Tạo project mới
1. Truy cập [figma.com](https://figma.com)
2. Đăng ký tài khoản miễn phí
3. Tạo Design file mới: "Contact App - Mockups"

Bước 2: Tạo Design System
1. Tạo page "Design System"
2. Định nghĩa Color Styles theo palette đã nêu
3. Tạo Text Styles cho typography
4. Tạo Components cho buttons, cards, inputs

Bước 3: Thiết kế Screens
1. Tạo page "Screens - Light Mode"
2. Tạo Frames với kích thước: 360x800 (Mobile) hoặc 375x812 (iPhone)
3. Design từng màn hình theo wireframes
4. Sử dụng Auto Layout để responsive

Bước 4: Tạo Prototype
1. Chuyển sang Prototype mode
2. Link các screens với interactions:
   - Click button → Navigate to screen
   - Swipe → Delete animation
3. Set animation: Smart Animate, Ease Out, 300ms

Bước 5: Export
- Export mockups: PNG 2x resolution
- Share prototype link để demo

 5.3. File Code Mẫu

 firestore.rules
```javascript
// Xem section 1.4
```

 firestore.indexes.json
```json
// Xem section 1.3
```

 contact.dart (Entity)
```dart
class Contact {
  final String id;
  final String ownerId;
  final String name;
  final String? phone;
  final String? email;
  final String? note;
  final List<String> tags;
  final bool favorite;
  final DateTime createdAt;
  final DateTime updatedAt;

  Contact({
    required this.id,
    required this.ownerId,
    required this.name,
    this.phone,
    this.email,
    this.note,
    this.tags = const [],
    this.favorite = false,
    required this.createdAt,
    required this.updatedAt,
  });
}
```

-

Ngày hoàn thành: 22/01/2026  
Người thực hiện: [Tên nhóm]  
Ghi chú: Mockups và prototype Figma cần được hoàn thiện và submit link riêng.


# buidinhsangg
