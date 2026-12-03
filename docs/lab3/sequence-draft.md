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
- SC-02: Reader, PremiumUser ReaderUI, ReaderService, AccessService, Book, Chapter, User
- SC-03: Reader, ReaderUI, ReaderService, AccessService, Book, User 
- SC-04: Reader, ReaderUI, ReaderService, AccessService, Book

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
openBookByLink(bookUrl)
getUserById(userId)
checkBookAuthorship(bookData, userId)
*userData\** -> AccessService
*unavaibleBookErrorData\** -> ReaderUI
renderAccessError(unavaibleBookErrorData)