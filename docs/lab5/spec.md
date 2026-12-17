## Завдання 5: Архітектура — компоненти, інтерфейси, залежності та межі системи

### Намір:
Побудувати повну Component Diagram для системи Online Library у синтаксисі PlantUML

### Порти:
pAccountUI - portIn - Порт між User і AccountUI
pReaderUI - portIn - Порт між User і ReaderUI
pAuthoringModUI - portin - Порт між Author, Moderator і AuthoringModUI
pCommunityUI - portin - Порт між User і CommunityUI
pOAuthOut - port - Порт між Google OAuth та AuthService
pNotifOut - port - порт між Email/ SMS Gateway та NotificationAdapter
pSubWebhookIn - port - порт між Subscription Service та SubscriptionCallbackAPI
pSubAPIOut - port - Порт між Subscription Service та SubscriptionAdapter

### Модулі:
#### 1. Account & Subscription
- **AccountUI** (<<web module\>>)
- **AccountAPI** (<<REST controller\>>)
- **SubscriptionCallbackAPI** (<<webhook controller\>>)
- **AuthService** (<<service\>>)
- **AccountService** (<<service\>>)
- **SubscriptionManager** (<<service\>>)
- **NotificationAdapter** (<<integration adapter\>>)
- **SubscriptionAdapter** (<<integration adapter\>>)
- **UserRepository** (<<repository\>>)

#### 2. Discovery & Reading
- **ReaderUI** (<<web module\>>)
- **ReaderAPI** (<<REST controller\>>)
- **CatalogService** (<<service\>>)
- **AccessService** (<<service\>>)
- **BookRepository** (<<repository\>>)
- **ChapterRepository** (<<repository\>>)
- **GenreRepository** (<<repository\>>)
- **BookmarkRepository** (<<repository\>>)

#### 3. Authoring & Moderation
- **AuthoringModUI** (<<web module\>>)
- **AuthoringModAPI** (<<REST controller\>>)
- **AuthoringService** (<<service\>>)
- **ModerationService** (<<service\>>)

#### 4. Shelves & Community
- **CommunityUI** (<<web module\>>)
- **CommunityAPI** (<<REST controller\>>)
- **ShelfService** (<<service\>>)
- **CommunityService** (<<service\>>)
- **ShelfRepository** (<<repository\>>)
- **ReviewRepository** (<<repository\>>)
- **CommentRepository** (<<repository\>>)

### Інтерфейси:
| Компонент | Provided-інтерфейс | Required-інтерфейси |
|---|---|---|
| AccountUI | — | IAccountAPI |
| ReaderUI | — | IReaderAPI |
| AuthoringModUI | — | IAuthoringModAPI |
| CommunityUI | — | ICommunityAPI |
| AccountAPI | IAccountAPI  | IAuthService, IAccountService, ISubscriptionManager |
| SubscriptionCallbackAPI | ISubscriptionWebhook | ISubscriptionManager |
| ReaderAPI | IReaderAPI | IReaderService, ICatalogService, IAuthService |
| AuthoringModAPI | IAuthoringModAPI | IAuthoringService, IModerationService, ICatalogService, IAuthService |
| CommunityAPI | ICommunityAPI | IShelfService, ICommunityService, IAuthService |
| AuthService | IAuthService | IUserRepository, IOAuthProvider |
| AccountService | IAccountService | IUserRepository, INotificationGateway |
| SubscriptionManager | ISubscriptionManager  | IUserRepository, ISubscriptionGateway |
| NotificationAdapter | INotificationGateway  | INotificationExternalAPI  |
| SubscriptionAdapter | ISubscriptionGateway  | ISubscriptionExternalAPI |
| ReaderService | IReaderService | IAccessControl, IAuthService, ISubscriptionManager, IBookRepository, IChapterRepository, IBookmarkRepository |
| CatalogService | ICatalogService | IBookRepository, IGenreRepository |
| AccessService | IAccessControl | IUserRepository |
| AuthoringService | IAuthoringService | IBookRepository, IChapterRepository, IGenreRepository |
| ModerationService | IModerationService | IBookRepository, IReviewRepository, ICommentRepository |
| ShelfService | IShelfService | IShelfRepository, IBookRepository |
| CommunityService | ICommunityService | IReviewRepository, ICommentRepository, IBookRepository |
| UserRepository | IUserRepository | IDbConnection |
| BookRepository | IBookRepository | IDbConnection |
| ChapterRepository | IChapterRepository | IDbConnection |
| GenreRepository | IGenreRepository | IDbConnection |
| BookmarkRepository | IBookmarkRepository | IDbConnection |
| ShelfRepository | IShelfRepository | IDbConnection |
| ReviewRepository | IReviewRepository | IDbConnection |
| CommentRepository | ICommentRepository | IDbConnection |
| OnlineLibraryDB | IDbConnection | — |
| Google OAuth 2.0 (зовн.) | IOAuthProvider | — |
| Email / SMS Gateway (зовн.) | INotificationExternalAPI | — |
| Subscription Service (зовн.) | ISubscriptionExternalAPI | ISubscriptionWebhook |

### Критерії прийняття:
- Компоненти охоплюють усі пакети UC, шари UI, API, сервісів, Data Access, БД та зовнішні інтеграції
- Межа системи чітко відокремлює внутрішні модулі від акторів і зовнішніх систем
- Правильно визначено всі інтерфейси без висячих або циклічних залежностей
- Кожен компонент, інтерфейс і залежність відповідає моделі даних
- Діаграма має коректний декларативний синтаксис PlantUML і правильно рендериться
- Діаграма є читабельною. В випадку, якщо привесту діаграму до читабельного вигляду виявляється складно передбачається генерація .html файлу для наочності з декларативного опису діаграми