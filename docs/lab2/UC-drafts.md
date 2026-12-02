### TODO in data model:
- Add User.phone attribute
- Add moderator to a model


### TODO there:
- Explain/extend at least 1 UC 

---

### Actors

- User
- Anonymus user
- Authorised user
- Premium user
- Moderator
- Author
- Subscription service (Коли сама ініціює взаємодію щодо зміни рівня підписки)

### Actors relations:

- User -> Anonimus user
- User -> Authorised user
- Authorised user -> Author
- Authorised user -> Premium user
- Authorised user -> Moderator

### Use cases

User data/account:
- Register an account
- Authorise
- Log-in with google
- Change pass
- Change name, surname, nickname
- Change login information (email, phone)
- Upgrade subscription
- Downgrade subscription
- Log-out
- Delete account

Reader:
- Search for a book by name
- Sort search results
- Filter search results
- Choose book
- Open reader
- Open reader of premium book
- Choose chapter
- Save chapter (add bookmark)
- Leave a comment
- Leave a review
- Vote +/- on a review

Shelfs:
- Add a shelf
- Edit a shelf
- Delete a shelf
- Add a book to a shelf

Author:
- Add a book draft
- Choose a book draft to edit
- Choose a genre of a book
- Edit name and description of a book
- Edit a book draft
- Publish a book

User:
- Open settings
- Choose page theme
- Choose reader style (by page, freely | vertical, horizontal)
- Switch between menu sections

Moderator:
- Accept book publishing
- Reject book publishing
- Block a book
- Block a comment
- Block a review