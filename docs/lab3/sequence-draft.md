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
- SC-02: Reader, ReaderUI, ReaderService, AccessService, Book, Chapter, User
- SC-03: Reader, ReaderUI, ReaderService, AccessService, Book, User 
- SC-04: Reader, ReaderUI, ReaderService, AccessService, Book

### Дії:

SC-01: Відкрити книгу (через UI) -> запит на отримання даних про книгу -> запит на отримання змісту книги -> отримання змісту книги -> відобразити зміст книги -> обрати главу (UI) -> запит на отримання повного тексту глави -> текст отримано -> відрендерити текст глави