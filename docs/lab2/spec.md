## Завдання 2: Вимоги та Use Cases

### Намір:
Створити структуровані вимоги та Use Cases для обраного домену. Зробити сценарії використання та трасування вглиб, щонаймешне, одноого прецедента. Оформити у вигляді: UC-діграми в PlanUML, user stories в Gherkin, функціональні вимоги в EARS, нефункціональні вимоги та матриця трасування.

**Заплановані виходи:** 3 артефакти: UC-діаграми, user stories, вимоги з трасуванням; специфікація spec.md та точка входу DEFENSE.md

### Actors

- User
- Anonymus user
- Authorised user
- Premium user
- Author
- Moderator
- Subscription system (Коли сама ініціює взаємодію щодо зміни рівня підписки) <<system\>>

### UCs
User:
- Search for a book by name <- <<extend\>> Sort search results; Filter search results
- Read a book

Anonymus User:
- Register an account
- Authorise <- <<extend\>> Log-in with google

Authorised user:
- Edit profile <- <<extend\>> Change pass; Change name, surname, nickname; Change login information (email, phone)
- Control subscription <- <<extend\>> Upgrade subscription; Cancel subscription
- Log-out <- <<extend\>> Delete account
- Save chapter (add bookmark)
- Leave a comment <- <<extend\>> Leave a review
- Vote +/- on a review
- Add a shelf <- <<extend\>> Edit a shelf <- <<extend\>> Add a book to a shelf; Remove a book from a shelf
- Delete a shelf

Premium User:
- Read a book <- <<extend\>> Read a premium book

Author:
- Add a book draft -> <<include\>> Choose a genre of a book
- Choose a book draft to edit <- <<extend\>> Edit name and description of a book; Edit a book draft
- Publish a book

Moderator:
- Accept book publishing
- Reject book publishing
- Block a book
- Block a comment
- Block a review

Subscription service: 
- Downgrade subscription

### Критеріїї прийняття:

- UC-diagram є повноцінно читабельною та повністю відповідає вимогам
- Один UC розписано вглиб кількома сценаріями
- Функціональні вимоги оформлені в EARS
- Розписані точні нефункціональні вимоги з числами і межами
- Вимоги однозначні та не суперечать одне одному
- Матриця трасування будує зв'язок N:M між FR, SC та UC
- Матриця не включає в себе NFR
- Вимоги виходять з user stories та покривають всі гілки сценаріїв включно з альтернативними
- Узгодження з моделлю даних [README.md](../README.md)