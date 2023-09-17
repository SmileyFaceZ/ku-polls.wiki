## Domain Model Polls:

***

![Domain-Model](https://cdn.discordapp.com/attachments/998122157844484116/1152977942041858159/IMG_0806.png)

### Description:
* User: Represents a user who can vote one time of each question in polls.
    - `username` (Required)
    - `password` (Required)
    - `email` (Optional)
    - `first_name` (Optional)
    - `last_name` (Optional)

* Question: Represent a question text in polls.
    - `question_text` (Required)

* Vote: Contain a user (from django.contrib.auth) and choice (from Choice class).
    - `user` (Foreign Key to django.contrib.auth)
    - `choice` (Foreign Key to Choice class)

* Choice: Represents a choice within a poll question..
    - `choice_text` (Required)

### Relations:
* User - Vote : One-to-Many - Each user can have many votes, but each vote is associated with only one user.
* Vote - Choice : One-to-One - Each vote corresponds to one Choice and each Choice can be voted for by only one user.
* Choice - Question : Many-to-One - Each choice belongs to one question, and each question can have many choices.
