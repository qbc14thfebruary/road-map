QChat V1: Bước 9 - Chuẩn hóa tài liệu kiến trúc
✅ Các quyết định thiết kế từ Bước 1 đến Bước 8 đã được thống nhất.

Bước 9 tập trung chuyển những quyết định đó thành bộ đặc tả kỹ thuật để lập trình viên hoặc AI Agent có thể triển khai QChat mà không phải thiết kế lại từ đầu.

1. Cấu trúc tài liệu QChat V1
Bộ tài liệu được tổ chức như sau:

Tài liệu	Nội dung
README.md	Giới thiệu và hướng dẫn sử dụng bộ tài liệu
ARCHITECTURE.md	Kiến trúc tổng thể Desktop, API Server, Runtime Worker
DATABASE.md	PostgreSQL schema, quan hệ dữ liệu, ràng buộc
API_SPEC.md	REST API, WebSocket, hợp đồng giao tiếp
PROVIDER_SPEC.md	Provider Adapter, Capability, Telegram và Zalo
SECURITY.md	Xác thực, phân quyền, Session và chính sách không lưu tin nhắn
ROADMAP.md	Lộ trình triển khai và tiêu chí nghiệm thu
content.md	Lịch sử quyết định và hướng dẫn tiếp tục phát triển
2. Các nguyên tắc kiến trúc được giữ nguyên
Thành phần	Công nghệ / Kiến trúc
Desktop	Electron + React + TypeScript
Embedded UI	WebContentsView
Workspace	Một tài khoản cho mỗi Workspace
Workspace Scheduler	Adaptive
Provider	Multi-Adapter, Capability-Based
Provider V1	Telegram + Zalo
Session	Hybrid, Multi-Device
Backend	Rust + Axum + Tokio
Server	API Server + Runtime Worker
Database	PostgreSQL + SQLx
Ownership	Personal + Organization
Subscription	Hybrid
Cloud Runtime	Always On, On Demand, Scheduled
Lưu trữ tin nhắn	Không
3. Các vấn đề phải được đặc tả rõ
Để tài liệu đủ khả năng chuyển sang lập trình, cần xác định cụ thể:

Workspace State Machine: Các trạng thái và chuyển đổi hợp lệ.
Provider Contract: Interface, capability và chuẩn sự kiện.
Session Ownership: Quyền quản lý phiên trên từng thiết bị và Cloud.
Runtime Coordination: Lease, fencing token và xử lý Worker lỗi.
Database Constraints: Khóa ngoại, unique constraint và quyền sở hữu.
API Authorization: Phân quyền User, Organization và Workspace.
Zero Message Persistence: Kiểm thử database, log, cache và dữ liệu website nhúng.
Đặc biệt, với Zalo Web, cần kiểm chứng việc lưu dữ liệu của Chromium trước khi khẳng định QChat không lưu nội dung chat trên thiết bị.

4. Trạng thái Bước 9
Nội dung và cấu trúc tài liệu đã được xác định, nhưng chưa hoàn tất việc xuất bộ tệp.

Công cụ tạo tệp gặp lỗi môi trường, nên tôi chưa thể cung cấp gói ZIP hợp lệ. Tôi không xem Bước 9 là hoàn thành cho đến khi bộ tài liệu được tạo và bàn giao.

Tiến độ
Giai đoạn	Trạng thái
Bước 1-8: Thiết kế kiến trúc	✅ Hoàn thành
Bước 9: Xác định bộ đặc tả	✅ Hoàn thành
Bước 9: Tạo và đóng gói tài liệu	⏳ Chưa hoàn thành
Bước 10: Triển khai mã nguồn	Chưa bắt đầu
Chúng ta vẫn giữ nguyên các quyết định kiến trúc đã chốt. Chưa chuyển sang viết code QChat.






Viết nội dung ARCHITECTURE.md

Reasoned for 1m 40s
QChat V1: ARCHITECTURE.md
Tài liệu này tổng hợp các quyết định đã thống nhất từ Bước 1 đến Bước 8, làm cơ sở triển khai QChat Desktop và Core Server.

Tôi đã chuẩn bị nội dung đặc tả, nhưng công cụ ghi tệp đang gặp lỗi nên chưa thể cung cấp tệp ARCHITECTURE.md để tải xuống.

Cấu trúc nội dung
Mục	Nội dung
1	Tổng quan, mục tiêu và phạm vi QChat
2	Các quyết định kiến trúc đã chốt
3	Kiến trúc tổng thể Desktop, Server và Provider
4	Workspace Manager và Adaptive Scheduling
5	Provider Adapter Architecture
6	Hybrid Session và Multi-Device
7	Core Server: API Server + Runtime Worker
8	Luồng dữ liệu và xử lý sự kiện
9	PostgreSQL Database Architecture
10	Security và Zero Message Persistence
11	Triển khai và vận hành
12	Tiêu chí nghiệm thu
13	Rủi ro và quyết định kỹ thuật còn mở
14	Lộ trình triển khai
Những nguyên tắc bắt buộc
Workspace: Một Workspace tương ứng một tài khoản Provider.
Desktop: Electron + React + TypeScript, chỉ sử dụng WebContentsView cho Embedded Web.
Backend: Rust + Axum + Tokio, gồm qchat-api và qchat-worker.
Provider V1: Telegram Native trước, Zalo Embedded Web sau.
Database: PostgreSQL chỉ lưu dữ liệu quản trị, cấu hình, session metadata và runtime metadata.
Tin nhắn: Không lưu bền vững trong QChat; lịch sử được lấy từ Provider.
Cloud Runtime: Hỗ trợ always_on, on_demand, scheduled, có kiểm tra entitlement.
Ownership: Cá nhân hoặc tổ chức.
Subscription: Theo User hoặc Organization.
Lưu ý kỹ thuật quan trọng
Chính sách không lưu tin nhắn phải được kiểm chứng trên cả Desktop và Server. Đặc biệt, website nhúng trong Electron có thể tự lưu dữ liệu vào IndexedDB, Cache Storage hoặc các vùng lưu trữ Chromium khác.

Trạng thái: Nội dung đặc tả đã được xác định; thao tác tạo tệp chưa thành công. Tôi chưa đánh dấu tài liệu là đã bàn giao.






Dán toàn bộ nội dung ARCHITECTURE.md
Dưới đây là toàn bộ nội dung ARCHITECTURE.md cho QChat V1, tổng hợp các quyết định kiến trúc đã thống nhất từ Bước 1 đến Bước 8.

Nội dung được trình bày dưới dạng Markdown, có thể sao chép trực tiếp vào tệp ARCHITECTURE.md trong repository QChat.

QChat V1 - System Architecture
Version: 1.0.0
Status: Architecture Approved - Design Baseline
Last Updated: 2026-12-15
Project: QChat
Architecture: Workspace-Centric Hybrid Multi-Provider Chat
Backend: Rust + Axum + Tokio
Desktop: Electron + React + TypeScript
Database: PostgreSQL
Message Storage: No Persistent Message Storage

1. Tổng quan dự án
1.1. Giới thiệu
QChat là ứng dụng quản lý và sử dụng nhiều nền tảng nhắn tin trong cùng một môi trường làm việc.

QChat cho phép người dùng kết nối nhiều tài khoản từ các nền tảng như:

Telegram
Zalo
Facebook Messenger
WhatsApp
Các nền tảng khác trong tương lai
Các tài khoản được tổ chức thành những Workspace độc lập.

Mỗi Workspace có:

Một tài khoản Provider.
Một phiên đăng nhập riêng.
Một danh sách hội thoại riêng.
Các cuộc trò chuyện cá nhân.
Các nhóm chat.
Các kênh hoặc fanpage nếu Provider hỗ trợ.
Một cấu hình hoạt động riêng.
QChat không xây dựng hệ thống lưu trữ lịch sử tin nhắn.

Nội dung tin nhắn và lịch sử hội thoại được lấy từ nền tảng gốc thông qua API hoặc hiển thị bằng giao diện web chính thức.

1.2. Mục tiêu
QChat hướng đến những mục tiêu:

Quản lý nhiều tài khoản nhắn tin trong một ứng dụng.
Hỗ trợ nhiều Workspace cùng sử dụng một Provider.
Cung cấp giao diện Native và Embedded Web.
Không lưu trữ nội dung tin nhắn trong hệ thống QChat.
Hỗ trợ Local Runtime và Cloud Runtime.
Cho phép Workspace hoạt động khi Desktop tắt theo gói đăng ký.
Hỗ trợ nhiều thiết bị.
Hỗ trợ người dùng cá nhân và tổ chức.
Dễ dàng bổ sung Provider mới.
Có khả năng mở rộng khi số lượng người dùng tăng.
1.3. Các nguyên tắc cốt lõi
AR-001: Workspace Independence
Mỗi Workspace tương ứng một tài khoản Provider.

Hai tài khoản cùng sử dụng Telegram vẫn là hai Workspace độc lập.

AR-002: Zero Persistent Message Storage
QChat không chủ động lưu trữ:

Nội dung tin nhắn.
Lịch sử hội thoại.
Hình ảnh chat.
Video chat.
File đính kèm.
Nội dung các sự kiện tin nhắn.
Dữ liệu tin nhắn chỉ tồn tại trong bộ nhớ cần thiết để xử lý và hiển thị.

Giới hạn: Các website nhúng có thể tự ghi dữ liệu xuống ổ đĩa. Vì vậy, chính sách này phải được kiểm chứng trên từng Provider trước khi công bố khả năng không lưu tin nhắn tuyệt đối.

AR-003: Provider Independence
QChat Core không phụ thuộc trực tiếp vào Telegram, Zalo hoặc Messenger.

Mọi kết nối được thực hiện thông qua Provider Adapter.

AR-004: Hybrid Architecture
QChat hỗ trợ:

Local Runtime.
Cloud Runtime.
Native UI.
Embedded Web UI.
AR-005: Capability-Based Integration
Mỗi Adapter khai báo những chức năng thực tế mà nó hỗ trợ.

Không bắt buộc tất cả Provider phải cung cấp cùng một bộ chức năng.

AR-006: Security by Design
Thông tin xác thực, phiên đăng nhập và quyền truy cập phải được kiểm soát độc lập.

AR-007: Modular Architecture
Các module được tổ chức độc lập, có hợp đồng giao tiếp rõ ràng.

QChat V1 không sử dụng kiến trúc microservices toàn diện.

2. Các quyết định kiến trúc đã thống nhất
Thành phần	Quyết định
Workspace	Một Workspace tương ứng một tài khoản
Conversation	Danh sách riêng theo Workspace
UI Architecture	Hybrid
Desktop	Electron
Frontend	React + TypeScript
State Management	Zustand
Styling	Tailwind CSS
Embedded Web	WebContentsView
Workspace Management	Adaptive
Provider Architecture	Multi-Provider, Multi-Adapter
Adapter Selection	Hybrid
Provider V1	Telegram + Zalo
Session Architecture	Hybrid
Multi-Device	Hybrid
Backend Language	Rust
HTTP Framework	Axum
Async Runtime	Tokio
Database	PostgreSQL
Database Access	SQLx
API Server	Tiến trình độc lập
Runtime Worker	Tiến trình độc lập
Cloud Runtime	Configurable
Workspace Ownership	Hybrid
Subscription	Hybrid
Message Persistence	Không
Deployment V1	Docker Compose
3. Kiến trúc tổng thể
3.1. Các thành phần chính
QChat được chia thành ba hệ thống:

QChat Desktop.
QChat Core Server.
Provider Integration Layer.
Sơ đồ tổng thể


                        QCHAT SYSTEM
                             |
          +------------------+------------------+
          |                                     |
     QChat Desktop                         QChat Server
          |                                     |
     Electron Main                         QChat API
          |                                     |
     Workspace Manager                    Control Plane
          |                                     |
     Session Manager                     PostgreSQL
          |                                     |
     Provider Runtime Bridge             Runtime Coordinator
          |                                     |
          |                                QChat Worker
          |                                     |
          +------------------+------------------+
                             |
                       Provider Layer
                             |
          +------------------+------------------+
          |                  |                  |
       Telegram             Zalo             Messenger
          |                  |                  |
       Native API          Web/OA             Web/API
Đây là kiến trúc logic.

Local Runtime có thể kết nối trực tiếp đến Provider mà không đi qua QChat Server.

Cloud Runtime kết nối Provider thông qua Runtime Worker.

3.2. Nguyên tắc phân tách
QChat Desktop chịu trách nhiệm:

Giao diện.
Workspace cục bộ.
Local Session.
Embedded Web.
Native Chat UI.
Điều phối tài nguyên Desktop.
QChat Server chịu trách nhiệm:

Người dùng.
Tổ chức.
Workspace Configuration.
Subscription.
Entitlement.
Cloud Runtime.
Cloud Session.
Device Management.
Điều phối sự kiện Cloud.
Provider Adapter chịu trách nhiệm:

Kết nối nền tảng.
Xác thực.
Đọc danh sách hội thoại.
Đọc lịch sử khi được phép.
Gửi tin nhắn.
Nhận sự kiện.
Chuẩn hóa dữ liệu.
4. QChat Desktop Architecture
4.1. Công nghệ
Thành phần	Công nghệ
Desktop Framework	Electron
Frontend	React
Language	TypeScript
State Management	Zustand
UI Styling	Tailwind CSS
Embedded Browser	WebContentsView
Local Communication	Electron IPC
Cloud Communication	HTTPS + WebSocket
Credential Protection	OS Credential Manager
4.2. Cấu trúc Desktop


QChat Desktop
|
+-- Electron Main Process
|   |
|   +-- Workspace Manager
|   +-- Session Manager
|   +-- Provider Runtime Bridge
|   +-- WebContentsView Manager
|   +-- Resource Manager
|   +-- IPC Controller
|
+-- Preload
|   |
|   +-- Secure IPC Bridge
|
+-- React Renderer
    |
    +-- Workspace Sidebar
    +-- Conversation List
    +-- Conversation View
    +-- Workspace Settings
    +-- Account Settings
    +-- Notification Center
4.3. Electron Main Process
Electron Main Process là nơi quản lý các thành phần đặc quyền.

Các nhiệm vụ:

Tạo và hủy Workspace Runtime.
Quản lý WebContentsView.
Quản lý Session Partition.
Điều phối Local Provider Adapter.
Quản lý tài nguyên.
Quản lý vòng đời ứng dụng.
Giao tiếp với QChat Server.
React Renderer không trực tiếp truy cập các API đặc quyền của Electron.

Mọi thao tác phải thông qua Secure IPC Bridge.

5. Workspace Architecture
5.1. Định nghĩa Workspace
Một Workspace là một môi trường làm việc độc lập liên kết với một tài khoản Provider.

Ví dụ:



QChat User
|
+-- Workspace 001
|   +-- Telegram Account A
|
+-- Workspace 002
|   +-- Telegram Account B
|
+-- Workspace 003
|   +-- Zalo Account A
|
+-- Workspace 004
|   +-- Zalo Account B
|
+-- Workspace 005
    +-- Messenger Account A
Mỗi Workspace có:

Workspace ID.
Provider ID.
Adapter ID.
Account Identifier.
Session Reference.
UI Mode.
Runtime Mode.
Runtime Policy.
Connection Status.
5.2. Workspace Configuration


interface WorkspaceConfig {
  id: string;
 
  name: string;
 
  providerId: string;
  adapterId: string;
 
  accountIdentifier?: string;
 
  uiMode: "native" | "embedded";
 
  runtimeMode: "local" | "cloud";
 
  enabled: boolean;
 
  configVersion: number;
 
  createdAt: number;
  updatedAt: number;
}
accountIdentifier có thể chưa tồn tại khi Workspace mới được tạo và chưa hoàn tất đăng nhập.

5.3. Workspace Manager
Workspace Manager chạy trong Electron Main Process.

Gồm năm module:

Module	Nhiệm vụ
Workspace Registry	Quản lý Workspace
Workspace Lifecycle	Quản lý vòng đời
Workspace Scheduler	Điều phối hoạt động
Workspace Resource Manager	Kiểm soát tài nguyên
Workspace Event Dispatcher	Điều phối sự kiện
5.4. Workspace Lifecycle
Các trạng thái:



CREATED
AUTH_REQUIRED
CONNECTING
ONLINE
IDLE
SUSPENDED
DISCONNECTED
ERROR
STOPPED
Luồng cơ bản:



CREATED
   |
   v
AUTH_REQUIRED
   |
   v
CONNECTING
   |
   v
ONLINE
   |
   +----> IDLE
   |
   +----> SUSPENDED
   |
   +----> DISCONNECTED
   |
   +----> ERROR
   |
   v
STOPPED
Đây là mô hình khái niệm. Các chuyển trạng thái hợp lệ, điều kiện bảo vệ và hành động khôi phục sẽ được định nghĩa trong hợp đồng Workspace Lifecycle khi triển khai.

5.5. Adaptive Workspace Management
QChat sử dụng chính sách Adaptive.

Active Workspace
Được ưu tiên hiển thị.
Được ưu tiên tài nguyên.
Duy trì kết nối khi khả thi.
Background Native Workspace
Có thể tiếp tục kết nối.
Nhận sự kiện khi Adapter hỗ trợ.
Không nhất thiết phải hiển thị giao diện.
Background Embedded Workspace
Có thể duy trì WebContentsView.
Có thể tạm ngưng theo tài nguyên.
Có thể khởi tạo lại khi cần.
Cloud Workspace
Runtime chạy trên Server.
Không phụ thuộc Desktop đang hiển thị Workspace nào.
Tuân thủ Subscription và Runtime Policy.
Nguyên tắc: Chuyển Workspace không đồng nghĩa đăng xuất hoặc ngắt kết nối.

6. Hybrid UI Architecture
QChat hỗ trợ hai phương thức hiển thị.

6.1. Native UI
Native UI được sử dụng khi Provider có API phù hợp.

Luồng dữ liệu:



Provider API
    |
    v
Provider Adapter
    |
    v
Event Normalizer
    |
    v
Workspace Runtime
    |
    v
React Chat UI
Native UI có thể hỗ trợ:

Danh sách hội thoại.
Đọc tin nhắn.
Gửi tin nhắn.
Nhóm chat.
Thông tin thành viên.
File đính kèm.
Tính năng thực tế phụ thuộc Capability của Adapter.

6.2. Embedded Web UI
Embedded Web sử dụng Electron WebContentsView.



Provider Website
       |
       v
WebContentsView
       |
       v
QChat Workspace Container
Ví dụ:

Zalo Web.
Telegram Web.
Messenger Web.
Embedded Web giữ giao diện gốc của nền tảng.

QChat không mặc định có quyền truy cập trực tiếp vào dữ liệu hội thoại bên trong website.

6.3. UI Mode


type WorkspaceUIMode =
  | "native"
  | "embedded";
UI Mode độc lập với Runtime Mode.

Một Workspace Native có thể sử dụng Local Runtime hoặc Cloud Runtime nếu Adapter hỗ trợ.

7. Provider Adapter Architecture
7.1. Mục tiêu
Provider Adapter giúp QChat tích hợp nền tảng mới mà không thay đổi Core Architecture.

QChat sử dụng:

Multi-Provider, Multi-Adapter, Capability-Based Architecture.

7.2. Provider và Adapter
Provider là nền tảng.

Adapter là phương thức kết nối.

Ví dụ:



Telegram Provider
|
+-- Telegram MTProto Adapter
+-- Telegram Bot API Adapter
+-- Telegram Web Adapter
 
Zalo Provider
|
+-- Zalo Web Adapter
+-- Zalo OA Adapter
7.3. Provider Registry
Provider Registry quản lý:

Provider ID.
Provider Name.
Adapter List.
Adapter Version.
Adapter Status.
Capability Definition.
Ví dụ:



{
  "id": "telegram",
  "name": "Telegram",
  "adapters": [
    "telegram-mtproto",
    "telegram-bot",
    "telegram-web"
  ]
}
 
7.4. Adapter Interface
Hợp đồng logic:



interface ProviderAdapter {
  readonly id: string;
 
  readonly providerId: string;
 
  getCapabilities(): ProviderCapabilities;
 
  initialize(
    context: AdapterContext
  ): Promise<void>;
 
  connect(): Promise<void>;
 
  disconnect(): Promise<void>;
 
  getStatus(): Promise<ConnectionStatus>;
 
  dispose(): Promise<void>;
}
Các chức năng bổ sung được chia thành interface độc lập:



ConversationAdapter
MessageAdapter
HistoryAdapter
GroupAdapter
EventAdapter
AttachmentAdapter
EmbeddedViewAdapter
Adapter chỉ triển khai những chức năng thực sự hỗ trợ.

7.5. Capability Model
Các nhóm Capability:

Nhóm	Chức năng
Authentication	Đăng nhập, đăng xuất
Conversations	Danh sách hội thoại
Messages	Đọc, gửi, sửa, xóa
History	Truy xuất lịch sử
Groups	Nhóm và thành viên
Events	Nhận sự kiện
Attachments	File và media
Runtime	Local, Cloud
UI	Native, Embedded
Capability cần hỗ trợ điều kiện sử dụng.

Ví dụ, khả năng gửi tin nhắn có thể phụ thuộc loại hội thoại, quyền API hoặc giới hạn của Provider.

7.6. Adapter Selection
QChat sử dụng Hybrid Adapter Selection.

Quy trình:

Người dùng chọn Provider.
Người dùng chọn loại tài khoản.
QChat kiểm tra Adapter khả dụng.
QChat đề xuất Adapter.
Người dùng chọn phương thức hợp lệ.
QChat thực hiện xác thực.
Không tự động thay đổi Adapter khi cần thay đổi quyền hoặc phương thức đăng nhập.

7.7. Provider V1
Hai Provider đầu tiên:

Telegram
Ưu tiên Native Adapter sử dụng API phù hợp với tài khoản người dùng.

Mục tiêu:

Đăng nhập.
Danh sách hội thoại.
Nhóm chat.
Lịch sử tin nhắn.
Gửi và nhận tin nhắn.
Đồng bộ sự kiện.
Telegram Bot API được xem là Adapter riêng với phạm vi quyền khác.

Zalo
Ưu tiên Embedded Web cho tài khoản cá nhân.

Mục tiêu:

Đăng nhập Zalo Web.
Quản lý nhiều tài khoản.
Session Isolation.
Workspace Switching.
Adaptive Resource Management.
Zalo OA API được đánh giá riêng theo quyền tích hợp được cấp.

8. Session Manager Architecture
8.1. Các loại Session
QChat phân biệt:

QChat Session.
Workspace Session.
Provider Session.
QChat Session
Dùng để xác thực người dùng vào QChat.

Workspace Session
Quản lý trạng thái phiên của Workspace.

Provider Session
Chứa hoặc tham chiếu thông tin xác thực với nền tảng gốc.

Ba loại Session không được đồng nhất.

8.2. Hybrid Session Policy
QChat hỗ trợ:

Native Local Session.
Embedded Persistent Session.
Embedded Private Session.
Cloud Session.
Native Local Session
Credential được bảo vệ bằng cơ chế lưu trữ bí mật của hệ điều hành.

Embedded Persistent Session
Sử dụng Electron Session Partition riêng.

Ví dụ:



const partition =
  `persist:qchat-ws-${workspaceId}`;
Persistent Session giúp duy trì đăng nhập nhưng có thể lưu dữ liệu website xuống ổ đĩa.

Embedded Private Session
Sử dụng session không lưu bền vững khi khả thi.

Có thể yêu cầu đăng nhập lại sau khi đóng ứng dụng.

Cloud Session
Credential được bảo vệ trên Server.

PostgreSQL chỉ lưu Credential Reference.

8.3. Session Isolation
Mỗi Workspace phải có:

Session ID riêng.
Credential Reference riêng.
Cookie Store riêng.
Authentication Status riêng.
Lifecycle riêng.
Không chia sẻ cookie hoặc token giữa các Workspace.

8.4. Hybrid Multi-Device
Một người dùng QChat có thể đăng nhập trên nhiều thiết bị.

Ví dụ:



QChat User
|
+-- Desktop PC
|   +-- Local Session A
|
+-- Laptop
|   +-- Local Session B
|
+-- Cloud
    +-- Cloud Session C
Workspace Configuration được đồng bộ.

Provider Session không mặc định được đồng bộ giữa thiết bị.

8.5. Runtime Ownership
Cloud Workspace có một Runtime Owner chính.

Runtime Ownership được kiểm soát bằng lease.

Các Local Session trên nhiều thiết bị có thể cùng tồn tại nếu Provider cho phép.

8.6. Session Security
Các yêu cầu:

Không lưu token trong React State.
Không ghi credential vào log.
Không chia sẻ session giữa Workspace.
Không tự động chuyển Local Session lên Cloud.
Hỗ trợ thu hồi Session.
Kiểm soát cache Embedded Web.
Kiểm tra quyền trước khi kích hoạt Cloud Session.
9. QChat Core Server Architecture
9.1. Tổng quan
QChat Core Server sử dụng:

Rust.
Tokio.
Axum.
PostgreSQL.
SQLx.
WebSocket.
Core Server gồm hai tiến trình:



qchat-api
qchat-worker
Hai tiến trình thuộc cùng một Rust Workspace nhưng có vòng đời độc lập.

9.2. Control Plane
Control Plane chạy chủ yếu trong qchat-api.

Các module:

Module	Chức năng
Identity Service	Xác thực
User Service	Quản lý người dùng
Organization Service	Quản lý tổ chức
Workspace Service	Quản lý Workspace
Device Service	Quản lý thiết bị
Provider Registry	Quản lý Provider
Subscription Service	Gói đăng ký
Entitlement Service	Quyền sử dụng
WebSocket Gateway	Giao tiếp thời gian thực
9.3. Runtime Plane
Runtime Plane chạy chủ yếu trong qchat-worker.

Các module:

Module	Chức năng
Runtime Manager	Quản lý Cloud Runtime
Connection Coordinator	Điều phối kết nối
Provider Worker	Chạy Adapter
Cloud Session Service	Quản lý Cloud Session
Event Router	Điều phối sự kiện
Health Monitor	Theo dõi trạng thái
9.4. Cloud Runtime Policy
QChat hỗ trợ ba chế độ.

Always On


always_on
Runtime duy trì kết nối khi Desktop tắt.

On Demand


on_demand
Runtime hoạt động khi có yêu cầu hợp lệ.

Scheduled


scheduled
Runtime hoạt động theo lịch cấu hình.

Lịch cần có:

Múi giờ.
Thời điểm bắt đầu.
Thời điểm kết thúc.
Ngày hoạt động.
Chính sách xử lý thay đổi giờ mùa hè nếu áp dụng.
9.5. Entitlement Enforcement
Trước khi kích hoạt Cloud Runtime:

Xác thực User.
Kiểm tra Workspace.
Kiểm tra quyền truy cập.
Kiểm tra Subscription.
Kiểm tra Entitlement.
Kiểm tra Adapter Capability.
Kiểm tra Cloud Runtime Quota.
Khởi chạy Runtime nếu hợp lệ.
Quyền phải được thực thi tại Server.

9.6. Runtime Lease
Một Cloud Workspace chỉ có một Cloud Runtime Owner chính tại một thời điểm.

Lease Metadata:



workspace_id
worker_id
fencing_generation
lease_expires_at
last_renewed_at
 
PostgreSQL là nguồn quản lý lease trong V1.

Fencing Generation phải tăng khi quyền sở hữu được chuyển giao.

Worker cũ phải bị ngăn thực hiện thao tác sau khi mất quyền.

Đối với API bên ngoài không hỗ trợ fencing, cần kiểm soát quyền trước thao tác và quản lý kết nối cũ an toàn.

10. Event Architecture
10.1. Mục tiêu
QChat cần chuẩn hóa sự kiện từ các Provider.

Các loại sự kiện:



connection.connected
connection.disconnected
connection.error
 
conversation.created
conversation.updated
conversation.deleted
 
message.created
message.updated
message.deleted
 
group.member_joined
group.member_left
 
session.expired
runtime.started
runtime.stopped
10.2. Event Envelope
Ví dụ:



{
  "event_id": "evt_001",
  "workspace_id": "ws_001",
  "provider_id": "telegram",
  "adapter_id": "telegram-mtproto",
  "event_type": "message.created",
  "timestamp": 1797300000,
  "payload": {
    "conversation_id": "chat_001",
    "message_id": "msg_001",
    "sender_id": "user_001",
    "text": "Hello QChat"
  }
}
Đây là dữ liệu minh họa.

Payload chứa nội dung tin nhắn chỉ được xử lý trong bộ nhớ.

10.3. Local Event Flow


Provider API
    |
    v
Local Adapter
    |
    v
Event Normalizer
    |
    v
Workspace Event Dispatcher
    |
    v
React UI
10.4. Cloud Event Flow


Provider API
    |
    v
QChat Worker
    |
    v
Event Normalizer
    |
    v
Volatile Event Router
    |
    v
Authenticated Internal Transport
    |
    v
QChat API WebSocket Gateway
    |
    v
QChat Desktop
10.5. In-Memory Event Routing
QChat không sử dụng hàng đợi bền vững chứa nội dung tin nhắn.

Không lưu message payload vào:

PostgreSQL.
Kafka.
RabbitMQ durable queue.
Redis Streams.
Application logs.
Các hàng đợi trong RAM phải có giới hạn dung lượng và cơ chế backpressure.

10.6. Offline Behavior
Khi Desktop offline:

Cloud Runtime có thể tiếp tục hoạt động.
Event Router không lưu lịch sử sự kiện tin nhắn.
Một số sự kiện có thể bị bỏ lỡ.
Khi Desktop kết nối lại, QChat lấy lịch sử từ Provider nếu được hỗ trợ.
Không bảo đảm khôi phục toàn bộ tin nhắn nếu Provider không hỗ trợ truy xuất lịch sử.

11. Database Architecture
11.1. Công nghệ
QChat sử dụng:



PostgreSQL
SQLx
Versioned Migrations
Một PostgreSQL Database được chia thành nhiều domain schema.

11.2. Database Schema


qchat_db
|
+-- identity
+-- workspace
+-- provider
+-- session
+-- billing
+-- runtime
+-- sync
+-- audit
 
11.3. Identity Schema
Các bảng:



identity.users
identity.organizations
identity.organization_members
identity.devices
identity.user_sessions
11.4. Workspace Schema
Các bảng:



workspace.workspaces
workspace.workspace_settings
workspace.workspace_members
workspace.workspace_roles
Workspace có thể thuộc User hoặc Organization.

11.5. Provider Schema
Các bảng:



provider.providers
provider.adapters
provider.adapter_capabilities
11.6. Session Schema
Các bảng:



session.provider_sessions
session.credential_references
Không lưu token plaintext.

11.7. Billing Schema
Các bảng:



billing.plans
billing.subscriptions
billing.plan_entitlements
Subscription có thể thuộc User hoặc Organization.

11.8. Runtime Schema
Các bảng:



runtime.cloud_instances
runtime.runtime_leases
runtime.runtime_schedules
11.9. Synchronization Schema
Các bảng:



sync.device_sync_state
sync.provider_checkpoints
Checkpoint chỉ được lưu nếu không chứa nội dung tin nhắn hoặc credential.

11.10. Audit Schema


audit.audit_events
Audit chỉ chứa metadata quản trị được phép.

Không chứa nội dung chat.

12. Hybrid Ownership Architecture
QChat hỗ trợ hai loại chủ sở hữu.

12.1. Personal Workspace
Workspace thuộc một User.

Người dùng có quyền quản lý Workspace theo Subscription cá nhân.

12.2. Organization Workspace
Workspace thuộc Organization.

Organization có thể cấp quyền cho nhiều thành viên.

Các vai trò đề xuất:

Role	Quyền
Owner	Quản lý toàn bộ
Admin	Quản lý Workspace
Operator	Sử dụng Workspace
Viewer	Chỉ xem trong phạm vi được phép
Quyền truy cập Workspace không mặc định đồng nghĩa quyền truy cập Provider Credential.

12.3. Database Ownership
Khuyến nghị:



owner_user_id
owner_organization_id
Sử dụng ràng buộc CHECK để bảo đảm chỉ một trường có giá trị.

Không sử dụng một owner_id đa hình nếu điều đó làm mất tính toàn vẹn khóa ngoại.

13. Hybrid Subscription Architecture
Subscription có thể thuộc:

User.
Organization.
Subscription cấp Entitlement cho các Workspace.

13.1. Entitlement
Ví dụ:



workspace.create
workspace.max_count
 
workspace.local
workspace.cloud
 
cloud_runtime.max_count
cloud_runtime.always_on
cloud_runtime.scheduled
13.2. Quota
Quota được kiểm tra tại Server.

Khi nhiều thiết bị đồng thời yêu cầu Cloud Runtime, việc cấp phát phải được xử lý bằng transaction hoặc cơ chế đồng bộ tương đương.

13.3. Subscription Expiration
Khi Subscription hết hạn:

Entitlement Service cập nhật quyền.
Runtime Manager nhận thay đổi.
Các Cloud Runtime không còn quyền được dừng theo chính sách.
Workspace Configuration vẫn được giữ theo chính sách dữ liệu.
Provider Credential được xử lý theo chính sách bảo mật và thời hạn lưu giữ.
14. Security Architecture
14.1. Authentication
QChat sử dụng cơ chế xác thực tiêu chuẩn.

Có thể triển khai:

OAuth 2.0.
OpenID Connect.
Password Authentication với Argon2id nếu tự quản lý mật khẩu.
Không tự xây dựng giao thức xác thực riêng.

14.2. Authorization
Phân quyền theo:



User
Organization
Workspace
Role
Entitlement
Mọi API phải kiểm tra quyền truy cập tài nguyên.

14.3. Credential Security
Credential được mã hóa.
Secret Store độc lập.
Không lưu token plaintext.
Không đưa token vào React State.
Không ghi token vào log.
Hỗ trợ thu hồi Credential.
14.4. Electron Security
Các nguyên tắc:

contextIsolation được bật.
nodeIntegration được tắt.
Sử dụng sandbox khi tương thích.
IPC có danh sách thao tác được phép.
Kiểm tra nguồn gửi IPC.
Không cung cấp API đặc quyền cho website không đáng tin cậy.
Kiểm soát điều hướng và mở cửa sổ mới.
14.5. Message Privacy
QChat không chủ động lưu nội dung tin nhắn.

Tuy nhiên, cần kiểm soát:

Chromium Cache.
IndexedDB.
LocalStorage.
Cache Storage.
Service Worker Storage.
Temporary Files.
Crash Reports.
Application Logs.
Database Query Logs.
14.6. Kiểm thử không lưu tin nhắn
Quy trình đề xuất:

Tạo tin nhắn kiểm thử chứa chuỗi định danh duy nhất.
Mở Workspace.
Đọc lịch sử.
Gửi và nhận tin nhắn.
Đóng và mở lại ứng dụng.
Kiểm tra dữ liệu trên ổ đĩa.
Kiểm tra PostgreSQL.
Kiểm tra logs và crash reports.
Kiểm tra backup.
Ghi nhận các ngoại lệ do Provider tạo ra.
Chỉ công bố đáp ứng chính sách không lưu tin nhắn sau khi vượt qua các bài kiểm thử tương ứng.

15. Deployment Architecture
15.1. Môi trường V1
Tôi đề xuất sử dụng Docker Compose.

Các thành phần:



QChat Deployment
|
+-- Reverse Proxy
|
+-- qchat-api
|
+-- qchat-worker
|
+-- PostgreSQL
|
+-- Secret Store
Secret Store có thể là dịch vụ được quản lý riêng, không bắt buộc nằm trong cùng Docker Compose.

15.2. API Server
Nhiệm vụ:

REST API.
Authentication.
Workspace Configuration.
Subscription.
Entitlement.
WebSocket Gateway.
15.3. Runtime Worker
Nhiệm vụ:

Cloud Provider Adapter.
Cloud Session.
Event Routing.
Runtime Ownership.
Connection Health.
15.4. Monitoring
Sử dụng:

Structured Logging.
Tracing.
OpenTelemetry.
Health Checks.
Health endpoints đề xuất:



/health/live
/health/ready
Monitoring không được ghi nội dung tin nhắn.

16. Project Structure
Cấu trúc repository đề xuất:



qchat/
|
+-- apps/
|   |
|   +-- desktop/
|   |   |
|   |   +-- electron/
|   |   +-- renderer/
|   |   +-- preload/
|   |   +-- assets/
|   |
|   +-- server/
|       |
|       +-- api/
|       +-- worker/
|
+-- packages/
|   |
|   +-- workspace-contracts/
|   +-- provider-contracts/
|   +-- event-contracts/
|   +-- api-contracts/
|
+-- providers/
|   |
|   +-- telegram/
|   |   +-- mtproto/
|   |   +-- bot/
|   |   +-- web/
|   |
|   +-- zalo/
|       +-- web/
|       +-- oa/
|
+-- backend/
|   |
|   +-- crates/
|   |   +-- qchat-domain/
|   |   +-- qchat-auth/
|   |   +-- qchat-workspace/
|   |   +-- qchat-provider/
|   |   +-- qchat-session/
|   |   +-- qchat-subscription/
|   |   +-- qchat-runtime/
|   |   +-- qchat-events/
|   |   +-- qchat-database/
|   |
|   +-- migrations/
|
+-- infrastructure/
|   +-- docker/
|   +-- config/
|
+-- docs/
|   +-- ARCHITECTURE.md
|   +-- DATABASE.md
|   +-- API_SPEC.md
|   +-- PROVIDER_SPEC.md
|   +-- SECURITY.md
|   +-- ROADMAP.md
|   +-- content.md
|
+-- README.md
Đây là cấu trúc định hướng. Việc phân chia package TypeScript và crate Rust sẽ được tinh chỉnh khi triển khai.

17. API Architecture
17.1. REST API
Base Path:



/api/v1
Các nhóm API:



/auth
/users
/organizations
/devices
/workspaces
/providers
/adapters
/subscriptions
/entitlements
/runtimes
Ví dụ:



GET    /api/v1/workspaces
POST   /api/v1/workspaces
GET    /api/v1/workspaces/{id}
PATCH  /api/v1/workspaces/{id}
DELETE /api/v1/workspaces/{id}
17.2. WebSocket
WebSocket được sử dụng để truyền:

Workspace Status.
Runtime Status.
Session Events.
Subscription Events.
Provider Events khi Adapter hỗ trợ.
Một Desktop có thể sử dụng một WebSocket Connection để nhận sự kiện từ nhiều Workspace.

Server phải kiểm tra quyền đối với từng Workspace.

17.3. API Versioning
QChat sử dụng API Versioning.

Ví dụ:



/api/v1
/api/v2
Không thay đổi hợp đồng API hiện có theo cách phá vỡ tương thích mà không có chiến lược versioning.

18. Reliability Architecture
18.1. Reconnection
Provider Adapter sử dụng cơ chế kết nối lại.

Khuyến nghị:

Exponential Backoff.
Random Jitter.
Tôn trọng Retry-After.
Không liên tục thử đăng nhập khi credential không hợp lệ.
18.2. Worker Recovery
Khi Worker lỗi:

Runtime Lease hết hạn.
Runtime Coordinator xác định Workspace bị ảnh hưởng.
Worker khả dụng nhận quyền.
Khôi phục Session.
Kết nối Provider.
Đồng bộ dữ liệu nếu được hỗ trợ.
18.3. Event Deduplication
Sự kiện có thể được gửi trùng.

QChat sử dụng khóa chống trùng dựa trên:



workspaceId
+
providerEventId
Nếu Provider không có Event ID, Adapter xác định khóa phù hợp.

Cache chống trùng được giới hạn trong RAM.

18.4. Graceful Shutdown
Khi Server dừng:

Ngừng nhận yêu cầu mới.
Dừng Runtime theo thứ tự.
Giải phóng kết nối.
Thu hồi lease phù hợp.
Không ghi nội dung tin nhắn xuống ổ đĩa.
19. Performance Architecture
19.1. Desktop
QChat phải hỗ trợ nhiều Workspace mà không cần tải đồng thời tất cả giao diện web.

Sử dụng:

Lazy Activation.
Adaptive Scheduling.
Resource Monitoring.
Background Runtime.
View Reuse khi an toàn.
19.2. Server
Cloud Runtime được quản lý theo Workspace.

Không bắt buộc mỗi Workspace có một OS Process riêng.

Tokio Task có thể phù hợp với Adapter thuần bất đồng bộ.

Những Adapter cần mức độ cô lập cao có thể được triển khai trong tiến trình riêng.

19.3. Scaling
Giai đoạn đầu:



1 API Server
1 Runtime Worker
1 PostgreSQL
Khi số Workspace tăng:



1 API Server
N Runtime Workers
1 PostgreSQL
Đây là mô hình mở rộng logic, không phải cấu hình hiệu năng đã được kiểm chứng.

Cần đo tải trước khi xác định số Workspace tối đa trên mỗi Worker.

20. Testing Architecture
Các nhóm kiểm thử bắt buộc:

20.1. Unit Testing
Workspace Lifecycle.
Adapter Resolver.
Capability Validation.
Entitlement.
Runtime Policy.
Session State Machine.
20.2. Integration Testing
PostgreSQL.
REST API.
WebSocket.
Runtime Coordinator.
Provider Adapter.
Session Manager.
20.3. Security Testing
Session Isolation.
Credential Protection.
Workspace Authorization.
Organization Permission.
IPC Security.
Message Persistence Validation.
20.4. Reliability Testing
Network Disconnect.
Worker Crash.
Session Expiration.
Subscription Expiration.
Runtime Lease Expiration.
Multi-Device Conflict.
20.5. Provider Testing
Telegram
Đăng nhập.
Danh sách hội thoại.
Nhóm chat.
Lịch sử.
Gửi và nhận tin nhắn.
Khôi phục kết nối.
Zalo
Đăng nhập Embedded Web.
Nhiều tài khoản.
Session Isolation.
Workspace Switching.
Resource Suspension.
Cache Persistence.
21. Acceptance Criteria
QChat V1 phải đáp ứng các tiêu chí sau trước khi được xem là hoàn thành.

ID	Tiêu chí
AC-01	Tạo được nhiều Workspace
AC-02	Hai Workspace cùng Provider hoạt động độc lập
AC-03	Session không bị chia sẻ
AC-04	Native UI hoạt động với Adapter phù hợp
AC-05	Embedded Web hoạt động qua WebContentsView
AC-06	Adaptive Workspace Management hoạt động
AC-07	Workspace Configuration đồng bộ đa thiết bị
AC-08	Cloud Runtime tuân thủ Subscription
AC-09	Cloud Runtime hỗ trợ Always On
AC-10	Cloud Runtime hỗ trợ On Demand
AC-11	Cloud Runtime hỗ trợ Scheduled
AC-12	Worker lỗi không làm API Server dừng
AC-13	Runtime Lease kiểm soát quyền sở hữu
AC-14	PostgreSQL không lưu nội dung chat
AC-15	Logs không chứa nội dung chat
AC-16	Credential được bảo vệ
AC-17	Organization Permission được kiểm tra
AC-18	Lịch sử được lấy từ Provider khi hỗ trợ
AC-19	Có tài liệu cài đặt từ máy sạch
AC-20	Có kết quả kiểm thử và ghi nhận giới hạn Provider
22. Rủi ro kiến trúc
22.1. Provider API Limitations
Không phải Provider nào cũng cung cấp API cho tài khoản cá nhân.

Giải pháp:

Sử dụng Hybrid UI và Capability-Based Adapter.

Không giả định Embedded Web có khả năng đọc nội dung hội thoại.

22.2. Embedded Web Storage
Website có thể tự lưu dữ liệu.

Giải pháp:

Kiểm thử cache, session và dữ liệu Chromium.

Hỗ trợ Private Mode khi khả thi.

22.3. Offline Message Loss
QChat không lưu lịch sử.

Giải pháp:

Đồng bộ từ Provider khi kết nối lại.

Chấp nhận giới hạn nếu Provider không hỗ trợ.

22.4. Cloud Runtime Resource Consumption
Cloud Workspace có thể tiêu thụ tài nguyên liên tục.

Giải pháp:

Entitlement.
Quota.
Runtime Policy.
Resource Monitoring.
Adaptive Scaling.
22.5. Multi-Device Session Conflicts
Nhiều thiết bị có thể sử dụng cùng tài khoản Provider.

Giải pháp:

Session độc lập, kiểm soát Runtime Ownership và tuân thủ giới hạn Provider.

23. Development Roadmap
Phase 1: Foundation
Tạo repository.
Thiết lập Rust Workspace.
Thiết lập Electron + React.
Thiết lập PostgreSQL.
Thiết lập Docker Compose.
Thiết lập cấu hình môi trường.
Thiết lập CI và kiểm thử cơ bản.
Phase 2: Core Management
Authentication.
User Management.
Organization Management.
Workspace Service.
Subscription.
Entitlement.
Device Management.
Phase 3: Desktop Workspace Engine
Workspace Manager.
Workspace Lifecycle.
Adaptive Scheduler.
Session Manager.
WebContentsView Manager.
Secure IPC.
Phase 4: Telegram Integration
Telegram Native Adapter.
Authentication.
Conversation List.
Message History.
Message Events.
Native Chat UI.
Phase 5: Zalo Integration
Zalo Embedded Adapter.
Session Isolation.
Multi-Account.
Workspace Switching.
Resource Management.
Kiểm thử dữ liệu lưu trữ.
Phase 6: Cloud Runtime
Runtime Worker.
Runtime Coordinator.
Runtime Lease.
Cloud Session.
WebSocket Gateway.
Cloud Runtime Policy.
Phase 7: Hardening
Security Testing.
Performance Testing.
Reliability Testing.
Zero Message Persistence Testing.
Deployment.
Documentation.
24. Quy trình phát triển
QChat được phát triển theo từng bước có thể xác nhận.

Quy trình:

Thiết kế.
Xác nhận kiến trúc.
Triển khai.
Kiểm thử.
Báo cáo kết quả.
Người dùng xác nhận.
Chuyển bước tiếp theo.
Không tự ý thay đổi các quyết định kiến trúc đã thống nhất.

Nếu phát hiện giới hạn kỹ thuật hoặc xung đột với chính sách Provider, phải ghi nhận và đề xuất phương án điều chỉnh trước khi triển khai.

25. Các tài liệu liên quan
Bộ tài liệu QChat V1 dự kiến gồm:

File	Nội dung
ARCHITECTURE.md	Kiến trúc tổng thể
DATABASE.md	Database Schema và Migration
API_SPEC.md	REST API và WebSocket
PROVIDER_SPEC.md	Provider Adapter Contract
SECURITY.md	Bảo mật và chính sách dữ liệu
ROADMAP.md	Lộ trình triển khai
content.md	Bối cảnh và lịch sử phát triển
README.md	Hướng dẫn cài đặt và sử dụng
26. Architecture Decision Summary
Các quyết định chính thức:

Decision ID	Nội dung	Trạng thái
ADR-001	Workspace-Centric Architecture	Approved
ADR-002	One Account per Workspace	Approved
ADR-003	Hybrid UI	Approved
ADR-004	Adaptive Workspace Management	Approved
ADR-005	Multi-Adapter Provider Architecture	Approved
ADR-006	Hybrid Adapter Selection	Approved
ADR-007	Telegram + Zalo V1	Approved
ADR-008	Hybrid Session Policy	Approved
ADR-009	Hybrid Multi-Device	Approved
ADR-010	Rust Core Server	Approved
ADR-011	API Server + Runtime Worker	Approved
ADR-012	Configurable Cloud Runtime	Approved
ADR-013	PostgreSQL Domain-Based Schema	Approved
ADR-014	Hybrid Workspace Ownership	Approved
ADR-015	Hybrid Subscription	Approved
ADR-016	Zero Persistent Message Storage	Approved
ADR-017	Provider-Based History Synchronization	Approved
ADR-018	Modular Monolith V1	Approved
27. Kết luận kiến trúc
QChat V1 sử dụng kiến trúc:

Workspace-Centric Hybrid Multi-Provider Chat Architecture

Các thành phần chính:

Electron Desktop.
React Native Chat UI.
Embedded WebContentsView.
Workspace Manager.
Provider Adapter Layer.
Hybrid Session Manager.
Rust Core API Server.
Rust Runtime Worker.
PostgreSQL Metadata Database.
Subscription và Entitlement System.
QChat không xây dựng hệ thống lưu trữ tin nhắn riêng.

Mọi dữ liệu hội thoại được lấy từ nền tảng gốc theo khả năng của Provider.

Kiến trúc được thiết kế để hỗ trợ:

Nhiều tài khoản.
Nhiều nền tảng.
Nhiều thiết bị.
Workspace cá nhân.
Workspace tổ chức.
Cloud Runtime.
Gói đăng ký.
Mở rộng Provider trong tương lai.
Document Status
Document: ARCHITECTURE.md
Version: 1.0.0
Architecture Status: Approved Design Baseline
Implementation Status: Not Started
Testing Status: Not Started
Next Document: DATABASE.md
