## Обраний домен: **Електронна бібліотека**

### Опис домену: 
Сайт-бібліотека, де користувачі можуть читати книги онлайн, а автори - розміщувати. 
Бібліотека працює за принципом платних підписок з 2ма рівнями доступу: базовий (безкоштовний) 
та преміум. 

### Передбачений функціонал: 
* Розміщення та редагування книги авторами, 
* Тегування книг за жанрами та піджанрами, 
* Онлайн читання книг користувачами, 
* Пошук за багатьма фільтрами (теги, назви, автори, рік, довжина, [...]), 
* Створення власних списків і рекомендацій користувачами, 
* Коментування книг, 
* Видання рецензій, 
* Підписка на авторів та жанри, 
* Рейтинг книг та авторів, 
* Автоматичні рекомендації книг користувачам.

### Out of scope: 
* Мобільний додатток, 
* Фізичні (офлайн) бібліотеки, 
* Друковані книги, 
* Аудіокниги, 
* Виплати авторам,
* Рецензії на серії книг,
* Історія та біллінг підписок - зберігаємо лише поточний стан підписки користувача,
* Коментарі на рецензії,

## Точки входу для перевірки:
* 1 завдання: [Defense-lab1](./docs/er-data-model/DEFENSE-lab1.md)


## ER-діаграма

```mermaid
erDiagram
    User {
        UUID id
        str nickname
        str name
        str surname
        str email
        str pass_hash
        enum sub_type
        str phone
        enum role
    }

    Book {
        UUID id
        str title
        str description
        enum status
    }

    BookMetadata {
        UUID id
        str isbn
        date publication_date
        int pages
        str language
    }

    Chapter {
        UUID id
        str name
        str description
        int chapter_number
        int start_page
        int end_page
    }

    Review {
        UUID id
        str text
        float rating
        enum status
    }

    Comment {
        UUID id
        str text
        enum status
    }

    Shelf {
        UUID id
        str name
        str description
    }

    Genre {
        UUID id
        str name
        str description
    }

    SubscriptionOnAuthor {
        UUID id
        enum notification_settings
        timestamp subscription_date
    }

    SubscriptionOnGenre {
        UUID id
        enum notification_settings
        timestamp subscription_date
    }

    User }|--o{ Book : "writes"
    User ||--o{ Shelf : "creates"
    User ||--o{ Review : "writes"
    User ||--o{ Comment : "writes"
    User ||--o{ SubscriptionOnAuthor : "subscribes"
    User ||--o{ SubscriptionOnAuthor : "is followed by"
    User ||--o{ SubscriptionOnGenre : "subscribes"

    Book ||--|| BookMetadata : "has"
    Book ||--|{ Chapter : "consists of"
    Book ||--o{ Review : "has"
    Book ||--o{ Comment : "has"
    Book }o--|{ Genre : "belongs to"

    Shelf }o--o{ Book : "contains"

    Genre ||--o{ SubscriptionOnGenre : "has"
    Genre ||--o{ Genre : "has subgenre"

```
