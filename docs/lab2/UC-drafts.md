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

User:
- Search for a book by name <- <<extend\>> Sort search results; Filter search results
- Read a book

Anonymus User:
- Register an account
- Authorise <- <<extend\>> Log-in with google

Authorised user:
- Edit profile -> <<include\>> Change pass; Change name, surname, nickname; Change login information (email, phone)
- Control subscription -> <<include\>> Upgrade subscription; Cancel subscription
- Log-out <- <<extend\>> Delete account
- Save chapter (add bookmark)
- Leave a comment <- <<extend\>> Leave a review
- Vote +/- on a review
- Add a shelf -> <<include\>> Edit a shelf -> <<include\>> Add a book to a shelf; Remove a book from a shelf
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