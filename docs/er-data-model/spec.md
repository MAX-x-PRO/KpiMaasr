## Завдання 1: ERD-діаграма

### Намір:
Описати модель зв'язків сутностей у домені ел. бібліотеки. Кінцевий результат — ERD-діаграма та текстове її представлення, які відповідають критеріям прийняття.

### ERD декларативно:

#### Сутності: 
User, Book, BookMetadata, Chapter, Review, Comment, Shelf (список книг), Genre, SubscriptionOnAuthor, SubscriptionOnGenre

#### Атрибути:

- **User**: id - UUID; nickname - str; name - str; surname - str; email - str; pass_hash - str; sub_type - enum (basic, premium); phone - str; role - enum (user, moderator)

- **Book**: id - UUID; title - str; description - str; status - enum (draft, published, archived, prem_published);

- **BookMetadata**: id - UUID; isbn - str; publication_date - date; pages - int; language - str;

- **Chapter**: id - UUID; name - str; description - str; chapter_number - int; start_page - int; end_page - int;

- **Review**: id - UUID; text - str; rating - float; status - enum (draft, pending, approved, rejected)

- **Comment**: id - UUID; text - str; status - enum (pending, approved, rejected)

- **Shelf**: id - UUID; name - str; description - str;

- **Genre**: id - UUID; name - str; description - str;

- **SubscriptionOnAuthor**: id - UUID; notification_settings - enum (all, recomend, nothing); subscription_date - timestamp; 

- **SubscriptionOnGenre**: id - UUID; notification_settings - enum (all, recomend, nothing); subscription_date - timestamp;

#### Зв'язки: 

- `User 1..N - 0..N Book`: Один автор може написати багато книг, або не писати їх зовсім, одна книга може мати не менше одного автора.

- `Book 1..1 - 0..N Review`: Одна книга може мати нуль або багато рецензій, але рецензія не може бути без книги, або бути одночасно до декількох.

- `Book 1..1 - 0..N Comment`: Одна книга може мати нуль або багато коментарів, але коментар не може бути без книги, або бути одночасно до декількох.

- `Book 0..N - 1..N Genre`: Книга може належати до 1 або багатьох жанрів, жанр може мати нуль або багато книг.

- `Book 1..1 - 1..N Chapter`: Одна книга може мати одну або багато глав, але кожна глава повинна належати до однієї книги.

- `Book 1..1 - 1..1 BookMetadata`: Один набір додаткових даних про книгу завжди відповідає одній книзі і навпаки

- `Shelf 0..N - 0..N Book`: Полиці може не належати книг, а може належити декілька; одна книга може бути на одній, декількох полицях, або не бути на них взагалі

- `Shelf 0..N - 1..1 User`: Користувач може створювати нуль або багато полиць, але полиця не може бути без користувача.

- `User 1..1 - 0..N Review`: Один користувач може написати нуль або багато рецензій, але рецензія не може бути без користувача, або бути одночасно до декількох.

- `User 1..1 - 0..N Comment`: Один користувач може написати нуль або багато коментарів, але коментар не може бути без користувача, або бути одночасно до декількох.

- `User 1..1 - 0..N SubscriptionOnAuthor`: Один користувач може підписатись на будь яку кількість авторів. Кожна підписка відноситься до одного корстувача

- `User 1..1 - 0..N SubscriptionOnAuthor`: Один автор може мати будь яку кількість підписників. Кожна підписка відноситься до одного автора

- `User 1..1 - 0..N SubscriptionOnGenre`: Один користувач може підписатись на будь яку кількість жанрів. Кожна підписка відноситься до одного корстувача
 
- `Genre 1..1 - 0..N SubscriptionOnGenre`: Один жанр може мати багато підписок. Кожна підписка відноситься до одного жанру

- `Genre 1..1 - 0..N Genre`: Один жанр може мати будь яку кількість піджанрів. Кожен піджанр відноситься рівно до одного жанру

### Критерії приняття:

- 3NF
- Узгодженість типів
- Відсутність непотрібних асооціативних сутностей (асоціативна сутність - тільки коли сам зв'язок має атрибути)
- Відсутність надлишкових сутностей і атрибутів
- Відпооовіднсть імен сутностей і атрибутів в ERD і в декларативному описі
- Можливі статуси (стани) сутностей однозначно визначаються атрибутами enum типу
- З зв'язків можна однозначно визначити бізнес-правила
- Відсутність фізичної моделі БД (`PK`, `FK`, індекси, типи даних (`NUMERIC(10, 2)`))
