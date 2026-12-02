### Comment 
Для побудови UC-діаграми в plantUML було прийнято рішення викорстати AI. Я викориситав звичайний **чатбот**, так як працювати з ШІ в межах цього проєкту планується не так часто, і це, **в рамках цього проекту є більш ефективне рішення** з точки зору затрат часу, ніж розбиратись з роботою з агентами

# Задача: Побудувати UC-діаграму

## Промт: 
Якщо це потрібно, задай уточнювальні питання щодо вигляду UCD і після відповіді (або одразу) згенеруй UC діаграму в plantUML синтаксисі виходячі з цієї специфікації та домену. Зверни увагу на вимогу читабельності діаграми
### Прикріплені файли: 
З попереднього (e58ac99a) коміту: [README.md](../../../README.md) [spec.md](../../lab2/spec.md) [UC-drafts.md](../../lab2/UC-drafts.md)
## Питання-Відповідь:
Якою мовою підписувати акторів і прецеденти (Use Cases) на діаграмі?

Англійською, як у UC-drafts.md (з виправленням одруківок)



Який формат краще обрати для читабельності (у чернетці ~30 прецедентів і 7 акторів)?

Одна загальна діаграма з групуванням прецедентів у пакети (підсистеми)



Як обробити дрібні розбіжності між UC-drafts.md та ER-моделлю в README.md?

Взяти за основу UC-drafts.md, але виправити очевидні include/extend (наприклад, Upgrade/Cancel як extend)

## Відповідь: 
Ось готова Use Case діаграма в синтаксисі PlantUML, структурована за підсистемами для максимальної читабельності:

```plantuml
@startuml
left to right direction
skinparam actorStyle awesome
skinparam packageStyle rectangle
skinparam nodesep 22
skinparam ranksep 60
skinparam shadowing false

skinparam rectangle {
    BorderColor #334155
    BackgroundColor #F8FAFC
}
skinparam package {
    BorderColor #94A3B8
    BackgroundColor #FFFFFF
    FontStyle bold
}
skinparam usecase {
    BackgroundColor #EFF6FF
    BorderColor #3B82F6
}

' === Actors ===
actor "User" as User
actor "Anonymous User" as Anon
actor "Authorized User" as Auth
actor "Premium User" as Prem
actor "Author" as Author
actor "Moderator" as Mod
actor "Subscription Service" as SubSys <<system>>

' Actor generalizations
User <|-- Anon
User <|-- Auth
Auth <|-- Prem
Auth <|-- Author
Auth <|-- Mod

' === System Boundary ===
rectangle "Online Library System" {

    package "Account & Subscription" {
        usecase "Register an account" as UC_Register
        usecase "Authorize" as UC_Authorize
        usecase "Log in with Google" as UC_GoogleLogin
        usecase "Log out" as UC_Logout
        usecase "Delete account" as UC_DeleteAcc
        usecase "Edit profile" as UC_EditProfile
        usecase "Change password" as UC_ChangePass
        usecase "Change name, surname, nickname" as UC_ChangeName
        usecase "Change login info\n(email, phone)" as UC_ChangeLogin
        usecase "Control subscription" as UC_ControlSub
        usecase "Upgrade subscription" as UC_UpgradeSub
        usecase "Cancel subscription" as UC_CancelSub
        usecase "Downgrade subscription" as UC_DowngradeSub

        UC_GoogleLogin ..> UC_Authorize : <<extend>>
        UC_DeleteAcc ..> UC_Logout : <<extend>>
        UC_ChangePass ..> UC_EditProfile : <<extend>>
        UC_ChangeName ..> UC_EditProfile : <<extend>>
        UC_ChangeLogin ..> UC_EditProfile : <<extend>>
        UC_UpgradeSub ..> UC_ControlSub : <<extend>>
        UC_CancelSub ..> UC_ControlSub : <<extend>>
    }

    package "Discovery & Reading" {
        usecase "Search for a book by name" as UC_Search
        usecase "Sort search results" as UC_Sort
        usecase "Filter search results" as UC_Filter
        usecase "Read a book" as UC_Read
        usecase "Read a premium book" as UC_ReadPrem
        usecase "Save chapter\n(add bookmark)" as UC_Bookmark

        UC_Sort ..> UC_Search : <<extend>>
        UC_Filter ..> UC_Search : <<extend>>
        UC_ReadPrem ..> UC_Read : <<extend>>
    }

    package "Shelves & Community" {
        usecase "Add a shelf" as UC_AddShelf
        usecase "Edit a shelf" as UC_EditShelf
        usecase "Delete a shelf" as UC_DelShelf
        usecase "Add a book to a shelf" as UC_AddToShelf
        usecase "Remove a book from a shelf" as UC_RemFromShelf
        usecase "Leave a comment" as UC_Comment
        usecase "Leave a review" as UC_Review
        usecase "Vote +/- on a review" as UC_VoteReview

        UC_AddToShelf ..> UC_EditShelf : <<extend>>
        UC_RemFromShelf ..> UC_EditShelf : <<extend>>
        UC_Review ..> UC_Comment : <<extend>>
    }

    package "Authoring & Moderation" {
        usecase "Add a book draft" as UC_AddDraft
        usecase "Choose a genre of a book" as UC_ChooseGenre
        usecase "Choose a book draft to edit" as UC_ChooseDraft
        usecase "Edit name and description" as UC_EditMeta
        usecase "Edit a book draft" as UC_EditDraft
        usecase "Publish a book" as UC_PublishBook

        usecase "Accept book publishing" as UC_AcceptBook
        usecase "Reject book publishing" as UC_RejectBook
        usecase "Block a book" as UC_BlockBook
        usecase "Block a comment" as UC_BlockComment
        usecase "Block a review" as UC_BlockReview

        UC_AddDraft ..> UC_ChooseGenre : <<include>>
        UC_EditMeta ..> UC_ChooseDraft : <<extend>>
        UC_EditDraft ..> UC_ChooseDraft : <<extend>>
    }
}

' === Actor Associations ===
User --> UC_Search
User --> UC_Read

Anon --> UC_Register
Anon --> UC_Authorize

Auth --> UC_Logout
Auth --> UC_EditProfile
Auth --> UC_ControlSub
Auth --> UC_Bookmark
Auth --> UC_AddShelf
Auth --> UC_EditShelf
Auth --> UC_DelShelf
Auth --> UC_Comment
Auth --> UC_VoteReview

Prem --> UC_ReadPrem

Author --> UC_AddDraft
Author --> UC_ChooseDraft
Author --> UC_PublishBook

Mod --> UC_AcceptBook
Mod --> UC_RejectBook
Mod --> UC_BlockBook
Mod --> UC_BlockComment
Mod --> UC_BlockReview

' Secondary system actor placed on the right
UC_DowngradeSub <-- SubSys

@enduml

```

#### Що виправлено та зроблено для читабельності

* **Групування та напрямок:** `left to right direction` із 4 логічними пакетами (`Account & Subscription`, `Discovery & Reading`, `Shelves & Community`, `Authoring & Moderation`) зменшує перетин ліній; системний актор `Subscription Service` винесений праворуч (`UC_DowngradeSub <-- SubSys`).
* **Виправлені одруківки:** `Anonymous User`, `Authorized User`, `Log in with Google`.
* **Уточнені `<<include>>` / `<<extend>>`:**
* `Upgrade subscription` і `Cancel subscription` оформлені як `<<extend>>` до `Control subscription` (користувач не виконує обидві дії одночасно).
* `Change password`, `Change name, surname, nickname`, `Change login info` оформлені як `<<extend>>` до `Edit profile`.
* `Add a book to a shelf` і `Remove a book from a shelf` оформлені як `<<extend>>` до `Edit a shelf`, а `Add a shelf` винесено окремим прецедентом.
* `Add a book draft ..> Choose a genre of a book : <<include>>` залишено як обов’язковий `<<include>>`, оскільки в ER-моделі зв’язок `Book }o--|{ Genre` є обов’язковим.

## Промт: 
Зроби файл більш читабельним
### Прикріплені файли:
[plantuml-diagram(1).png](.\plantuml-diagram(1).png)

## Відповідь: 
На скріншоті видно головну проблему великих Use Case діаграм у PlantUML: автоматичний рушій компонування (Graphviz) розтягує полотно по вертикалі, а довгі стрілки від `Authorized User` та `User` огинають усю схему з усіх боків, створюючи «спагеті» з перетинів. Також актор `Subscription Service` опинився зверху замість правого краю.

Щоб зробити схему значно компактнішою, збалансованою по ширині та прибрати довгі обхідні лінії, варто застосувати кілька прийомів:

1. **Ортогональні лінії (`skinparam linetype ortho`)** — замість довгих плавних дуг, які огинають усю діаграму, стрілки стануть чіткими прямими ламаними під кутом 90°. Це радикально зменшує візуальний шум.
2. **Розділення ролей акторів візуально** — оскільки `Authorized User` має 9 прямих зв'язків у різні пакети, лінії від нього тягнуться через усю діаграму. Можна винести дочірніх акторів (`Moderator`, `Author`, `Premium User`) або правіше, або згрупувати зв'язки через приховані лінії (`-[hidden]-`) так, щоб пакети стояли навпроти відповідних акторів.


3. **Компактніше розміщення пакетів** — прибравши `left to right direction` або налаштувавши `nodesep` та `ranksep` разом із групуванням пакетів у 2 колонки (через приховані зв'язки між пакетами), діаграма перестане бути надто високою й вузькою.
4. **Фіксація правого актора** — замість `UC_DowngradeSub <-- SubSys` краще використати `UC_DowngradeSub -right-> SubSys` або розмістити його з правого боку за допомогою прихованих напрямків, щоб він не «полетів» угору.


5. **Кольорове кодування зв'язків та стереотипів** — приглушені сірі стрілки для `<<extend>>` / `<<include>>` та трохи яскравіші для основних дій акторів допоможуть оку миттєво зчитувати головні сценарії, не гублячись у другорядних розширеннях.

### Код із поясненнями та коментарями

```plantuml
@startuml
' Використовуємо напрямок зліва направо, але контролюємо сітку прихованими лініями
left to right direction

' Робимо лінії ортогональними (під прямим кутом) — це прибирає величезні дуги по краях
skinparam linetype ortho

' Налаштування відступів для компактності та чіткості
skinparam nodesep 18
skinparam ranksep 55
skinparam padding 6
skinparam shadowing false
skinparam roundcorner 8

' Стилізація шрифтів та кольорів для кращої візуальної ієрархії
skinparam defaultFontName "Segoe UI", Arial, sans-serif
skinparam defaultFontSize 13

skinparam actor {
    Style awesome
    BackgroundColor #E2E8F0
    BorderColor #475569
    FontStyle bold
}

skinparam rectangle {
    BorderColor #334155
    BorderThickness 1.5
    BackgroundColor #F8FAFC
    FontSize 16
    FontStyle bold
}

skinparam package {
    BorderColor #94A3B8
    BackgroundColor #FFFFFF
    FontStyle bold
    FontColor #1E293B
}

skinparam usecase {
    BackgroundColor #EFF6FF
    BorderColor #3B82F6
    FontColor #0F172A
    ArrowColor #64748B
}

' === Актори (розташовані логічно по ієрархії) ===
actor "User" as User
actor "Anonymous User" as Anon
actor "Authorized User" as Auth
actor "Premium User" as Prem
actor "Author" as Author
actor "Moderator" as Mod

' Системний актор виділений іншим кольором
actor "Subscription Service" as SubSys <<system>> #FEF3C7;line:D97706

' Успадкування акторів (вертикальне вирівнювання для охайного дерева зліва)
User <|-- Anon
User <|-- Auth
Auth <|-- Prem
Auth <|-- Author
Auth <|-- Mod

' Допоміжні приховані лінії, щоб вибудувати спеціалізованих акторів у рівний стовпчик
Anon -[hidden]down- Auth
Prem -[hidden]down- Author
Author -[hidden]down- Mod

' === Межі системи ===
rectangle "Online Library System" {

    ' Розбиваємо пакети на 2 колонки за допомогою прихованих зв'язків,
    ' щоб діаграма не була занадто витягнутою по вертикалі

    package "Discovery & Reading" as Pkg_Read {
        usecase "Search for a book by name" as UC_Search
        usecase "Sort search results" as UC_Sort
        usecase "Filter search results" as UC_Filter
        usecase "Read a book" as UC_Read
        usecase "Read a premium book" as UC_ReadPrem
        usecase "Save chapter\n(add bookmark)" as UC_Bookmark

        UC_Sort ..> UC_Search : <<extend>>
        UC_Filter ..> UC_Search : <<extend>>
        UC_ReadPrem ..> UC_Read : <<extend>>
    }

    package "Account & Subscription" as Pkg_Acc {
        usecase "Register an account" as UC_Register
        usecase "Authorize" as UC_Authorize
        usecase "Log in with Google" as UC_GoogleLogin
        usecase "Log out" as UC_Logout
        usecase "Delete account" as UC_DeleteAcc
        usecase "Edit profile" as UC_EditProfile
        usecase "Change password" as UC_ChangePass
        usecase "Change name, surname, nickname" as UC_ChangeName
        usecase "Change login info\n(email, phone)" as UC_ChangeLogin
        usecase "Control subscription" as UC_ControlSub
        usecase "Upgrade subscription" as UC_UpgradeSub
        usecase "Cancel subscription" as UC_CancelSub
        usecase "Downgrade subscription" as UC_DowngradeSub

        UC_GoogleLogin ..> UC_Authorize : <<extend>>
        UC_DeleteAcc ..> UC_Logout : <<extend>>
        UC_ChangePass ..> UC_EditProfile : <<extend>>
        UC_ChangeName ..> UC_EditProfile : <<extend>>
        UC_ChangeLogin ..> UC_EditProfile : <<extend>>
        UC_UpgradeSub ..> UC_ControlSub : <<extend>>
        UC_CancelSub ..> UC_ControlSub : <<extend>>
    }

    package "Shelves & Community" as Pkg_Comm {
        usecase "Add a shelf" as UC_AddShelf
        usecase "Edit a shelf" as UC_EditShelf
        usecase "Delete a shelf" as UC_DelShelf
        usecase "Add a book to a shelf" as UC_AddToShelf
        usecase "Remove a book from a shelf" as UC_RemFromShelf
        usecase "Leave a comment" as UC_Comment
        usecase "Leave a review" as UC_Review
        usecase "Vote +/- on a review" as UC_VoteReview

        UC_AddToShelf ..> UC_EditShelf : <<extend>>
        UC_RemFromShelf ..> UC_EditShelf : <<extend>>
        UC_Review ..> UC_Comment : <<extend>>
    }

    package "Authoring & Moderation" as Pkg_Mod {
        usecase "Add a book draft" as UC_AddDraft
        usecase "Choose a genre of a book" as UC_ChooseGenre
        usecase "Choose a book draft to edit" as UC_ChooseDraft
        usecase "Edit name and description" as UC_EditMeta
        usecase "Edit a book draft" as UC_EditDraft
        usecase "Publish a book" as UC_PublishBook

        usecase "Accept book publishing" as UC_AcceptBook
        usecase "Reject book publishing" as UC_RejectBook
        usecase "Block a book" as UC_BlockBook
        usecase "Block a comment" as UC_BlockComment
        usecase "Block a review" as UC_BlockReview

        UC_AddDraft ..> UC_ChooseGenre : <<include>>
        UC_EditMeta ..> UC_ChooseDraft : <<extend>>
        UC_EditDraft ..> UC_ChooseDraft : <<extend>>
    }

    ' Примусове розташування пакетів у сітку 2x2 для компактності
    Pkg_Read -[hidden]down- Pkg_Acc
    Pkg_Comm -[hidden]down- Pkg_Mod
}

' === Зв'язки акторів із прецедентами ===
' Робимо лінії акторів трохи темнішими та товстішими для контрасту з <<extend>>

User -[#1E293B]-> UC_Search
User -[#1E293B]-> UC_Read

Anon -[#1E293B]-> UC_Register
Anon -[#1E293B]-> UC_Authorize

Auth -[#2563EB]-> UC_Logout
Auth -[#2563EB]-> UC_EditProfile
Auth -[#2563EB]-> UC_ControlSub
Auth -[#2563EB]-> UC_Bookmark
Auth -[#2563EB]-> UC_AddShelf
Auth -[#2563EB]-> UC_EditShelf
Auth -[#2563EB]-> UC_DelShelf
Auth -[#2563EB]-> UC_Comment
Auth -[#2563EB]-> UC_VoteReview

Prem -[#7C3AED]-> UC_ReadPrem

Author -[#059669]-> UC_AddDraft
Author -[#059669]-> UC_ChooseDraft
Author -[#059669]-> UC_PublishBook

Mod -[#DC2626]-> UC_AcceptBook
Mod -[#DC2626]-> UC_RejectBook
Mod -[#DC2626]-> UC_BlockBook
Mod -[#DC2626]-> UC_BlockComment
Mod -[#DC2626]-> UC_BlockReview

' Жорстко фіксуємо системного актора праворуч від UC_DowngradeSub
UC_DowngradeSub <-[#D97706]right- SubSys

@enduml

```


### Порада щодо подальшого спрощення (за потреби)

Якщо діаграма все ще здається перевантаженою через 9 стрілок від `Authorized User`, у стандартах UML прийнято групувати дрібні CRUD-дії (наприклад, *Add / Edit / Delete a shelf* об'єднати в один прецедент *Manage shelves*, а *Accept / Reject / Block* — в *Moderate content* із розширеннями) або розбивати одну велику діаграму на 2–3 окремі за підсистемами. Якщо це навчальна робота, де кожен пункт має бути окремим овалом — поточна версія із кольоровим кодуванням і ортогональними лініями вже повністю вирішить проблему візуальної каші.

## Аудит:

Отримана [діаграма](../../lab2/UC-diagram.png) є читабельною та задовільняє всім вимогам до UC-diagram в [spec.md](../../lab2/spec.md). Тож **статус - прийнято**

### Використана модель
Gemini 4 Hydrogen