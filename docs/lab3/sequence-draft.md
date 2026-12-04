### Учасники сценарію:

Actors:
- Reader - читач, ініціює дії
- PremiumUser - читач з активною підпискою
Boundary:
- ReaderUI - клієнтська частина, приймає запити, рендерить список глав, текст глави і т.д
Control:
- ReaderService - перевіряє книгу на статус та контролює процес відкриття книги
- AccessService - Перевіряє права доступу до книги у користувача
Entitys
- Book - сама книга, її дані
- Chapter - глава книги і її текст
- User - обліковий запис читача, наявність підписки

### Розподіл:

- SC-01: Reader, ReaderUI, ReaderService, Book, Chapter
- SC-02: PremiumUser ReaderUI, ReaderService, AccessService, Book, Chapter, User
- SC-03: Reader, ReaderUI, ReaderService, AccessService, Book, User 
- SC-04: Reader, ReaderUI, ReaderService, AccessService, Book, User

### Дії:

SC-01: Відкрити книгу (через UI) -> запит на отримання даних про книгу -> запит на отримання змісту книги -> отримання змісту книги -> відобразити зміст книги -> обрати главу (UI) -> запит на отримання повного тексту глави -> текст отримано -> відрендерити текст глави (UI)

SC-02: Відкрити книгу (через UI) -> запит на отримання даних про книгу -> запит на перевірку прав доступу -> запит даних про підписку користувача -> підтвердження активної підписки -> запит на отримання змісту книги -> отримання змісту книги -> відобразити зміст книги -> обрати главу (UI) -> запит на отримання повного тексту глави -> текст отримано -> відрендерити текст глави (UI)

SC-03: Відкрити книгу (через UI) -> запит на отримання даних про книгу -> запит на перевірку прав доступу -> запит даних про підписку користувача -> відмова в доступі -> поверненя помилки доступу та пропозицію підписки -> відрендерити помилку дооступу та проопозицію підписки (UI)

SC-04: Відкрити книгу за прямим посиланням (UI) -> запит на отримання даних про книгу -> запит на перевірку авторства -> запит на отримання даних про користувача -> відмова в доступі -> повернення помилки -> рендер помилки (UI)

Потрібні дії та *сутності(\*)*(SC-01):
- openBook(bookId)
- getBookData(bookId)
- *bookData\** -> до ReaderService
- getChaptersById(bookId)
- *chaptersList\** -> до ReaderUI
- renderChapterItem(chapter)
- renderChapterList(chapterList)
- selectChapter(chapterId)
- getChapterText(chapterId)
- getChapterTextById(chapterId)
- *chapterText\** -> до ReaderUI
- renderChapterText(chapterText)

Невистачаючі дії та сутності(SC-02):
- checkBookAccess(bookData, userId)
- getUserSubscription(userId)
- *subscriptionData\** -> до AccessSevrice
- *accessGranted\** -> до ReaderService

Невистачаючі дії та сутності(SC-03):
- *errorData\** -> ReaderService
- getSubsubscriptionOffer(errorData)
- *subscriptionOffer\** -> ReaderUI
- renderSubsubscriptionOffer(errorData)

Невистачаючі дії та сутності(SC-04):
- openBookByLink(bookUrl)
- getUserById(userId)
- checkBookAuthorship(bookData, userId)
- *userData\** -> AccessService
- *unavaibleBookErrorData\** -> ReaderUI
- renderAccessError(unavaibleBookErrorData)

Окремі блоки:

SC-01: 
- alt [bookData,status == "published"] - ReaderService -> getChaptersByid(bookId) -> (return)chaptersList; else [bookData.status != "published"] -> (return)unavaibleBookError 
- alt [chaptersList != null] - ReaderUI -> (return)renderChaptersList(chaptersList); else [chaptersList == null] -> (return)renderAccessError(unavaibleBookErrorData)
- loop [для кожної глави в chaptersList] - RenderUi -> renderChapterItem(chaptersList)

SC-02: 
- alt [bookData.status == "prem_puplished" && subscriptionData.sub_type == "prem"] - AccessService -> (return)accessGranted; else -> (return)errorData
- alt [accessGranted] - ReaderService -> getChaptersById(bookId) -> (return)chaptersList; else [errorData != null] -> (return)errorData
- alt [chaptersList != null] - ReaderUI -> (return)renderChaptersList(chaptersList); else [chaptersList == null] -> (return)renderAccessError(unavaibleBookErrorData)
- loop [для кожної глави в chaptersList] - RenderUi -> renderChapterItem(chaptersList)

SC-03: 
- alt [userId != null] - AccessService -> getUserSubscription(userId) -> (return)subscriptionData -> [subscriptionData.sub_type == "basic"] -> (return)errorData; else [userId == null] -> (return)errorData
- opt [errorData != null] - ReaderService -> getSubscriptionOffer(errorData) -> (return)subscriptionOffer
- par: [Відображення відмови та пропозиції] - ReaderUI -> (return)renderAccessError(errorData); and -> (return)renderSubscriptionOffer(subscriptionOffer)

SC-04: 
- opt [bookData.status == "draft" || bookData.status == "archived"] - ReaderService -> checkBookAuthorship(bookData, userId)
- alt [userId != null] - AccessService -> getUserById(userId) -> (return)userData -> [userData.id != bookData.authorId] (return)errorData; else [userId == null] -> (return)errorData
- opt [errorData != null] - ReaderService -> (return)unavaibleBookErrorData