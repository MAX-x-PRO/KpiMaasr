## Актори

User (anonymous, authorized, premium), author, moderator


## Компоненти:

### Зовнішні:

- Subscription Service
- OAuth
- Email service

### UI layer
- ReaderUI
- AccountUI
- CommunityUI
- AuthoringModUI

### API layer
- ReaderAPI - читання, вибір книг
- AccountAPI - все про акаунт і підписку
- AuthoringModAPI - авторизація та модерація
- ComunityAPI - полиці, коментарі, все, що пов'язано з комьюніті

### Services layer:
- ReaderService - читати книгу
- AccessService - сервіс перевірки доступів до книг
- AccountService - редагування профілів
- SubscriptionService - Відповідає за підписку
- ShelfService - полиці
- CommunityService - коментарі, рецензії
- ModerationService - модерація коментарів/книг

### Data-access:
- BookRepository (Book, BookMetadata, User—Book)
- ChapterRepository (Chapter)
- UserRepository (User)
- GenreRepository (Genre)
- ShelfRepository (Shelf, Shelf—Book)
- ReviewRepository (Review)
- CommentRepository (Comment)

### База даних:
**LibraryDB**: User, Book, BookMetadata, Chapter, Genre, Shelf, Review, Comment

### Інтерфейси:

- UI: IReaderAPI, IAccountAPI, ICommunityAPI, IAuthoringModAPI
- Webhook: Subscription Service -> ISubscriptionWebhook
- API: IReaderService, ICatalogService, IAuthService, IAccountService, ISubscriptionManager, IShelfService, ICommunityService, IAuthoringService, IModerationService
- Services: IAccessControl, ISubscriptionGateway, INotificationGateway
- Services -> repos: IBookRepository, IChapterRepository, IUserRepository, IGenreRepository, IShelfRepository, IReviewRepository, ICommentRepository, IBookmarkRepository
- Repositories: IDbConnection
- External APIs: IOAuthProvider, ISubscriptionExternalAPI, INotificationExternalAPI