# Backend Fundamentals

> **Warning: Frameworks Change, Fundamentals Are Forever.**
> This path is designed to build a rock-solid foundation in core backend concepts, making you a more effective and adaptable engineer, no matter what technology you use next.



### Introduction and what is the backend 

> Must Take All

1. [ Frontend vs Backend ](https://www.youtube.com/watch?v=vwvPFuh7ZDs&pp=ygUd2KPZitipINmH2Ygg2KfZhNio2KfZgyDYp9mG2K8%3D)

2. [ Backend Introduction ](https://www.youtube.com/watch?v=BsSWavT3Gps&t=286s&pp=ygUd2KPZitipINmH2Ygg2KfZhNio2KfZgyDYp9mG2K8%3D)

---

### HTML & CSS Crash Course

> Pick one from here

-  [ CodeZilla ](https://www.youtube.com/watch?v=aHzw_8wWl48&pp=ygUYaHRtbCBhcmFiaWMgY3Jhc2ggY291cnNl)

- [ Yehia Teach ](https://www.youtube.com/watch?v=Pwatx1n1Ws0&t=6s&pp=ygUYaHRtbCBhcmFiaWMgY3Jhc2ggY291cnNl)

- [ Abdelrahman Gamal ](https://www.youtube.com/watch?v=q3yFo-t1ykw&pp=ygUYaHRtbCBhcmFiaWMgY3Jhc2ggY291cnNl)



`Task` -> Try to build at least 2 projects using what you learn.

---

### Git & Github

> Pick one from here

- [ Big Data ](https://www.youtube.com/watch?v=Q6G-J54vgKc&t=5146s&pp=ygUiZ2l0IGFuZCBnaXRodWIgY3Jhc2ggY291cnNlIGFyYWJpYw%3D%3D) **Recommended**

- [ Tarek Alabd ](https://www.youtube.com/watch?v=5i_FzxdqWc8&t=4941s&pp=ygUiZ2l0IGFuZCBnaXRodWIgY3Jhc2ggY291cnNlIGFyYWJpYw%3D%3D)

- [ Gareeb Elshaikh ](https://www.youtube.com/watch?v=fDkR0TDR9dI&t=1583s&pp=ygUiZ2l0IGFuZCBnaXRodWIgY3Jhc2ggY291cnNlIGFyYWJpYw%3D%3D)


`Task` -> Push your html & css projects on github using git.

---

### Networks Basics

> Must take all.

1. [ Netwok Basics ](https://www.youtube.com/watch?v=q6tUCEUqxTQ&list=PL8s4OGp0649_e_Wbz5MlBgW5rBW-9hD0c)

3. [ OSI Model ](https://www.youtube.com/watch?v=A31bxOyj5mk)

2. [ HTTP Protocol ](https://www.youtube.com/watch?v=pi4gaFDBtMc)


`Task` -> Write a **linkedin** Post for what have you learned about the networks. 


---

### Databases 

> Must Take All

1. [ SQL Crash Course ](https://www.youtube.com/watch?v=HXV3zeQKqGY)

2. [ Mongodb Crash Course ](https://www.youtube.com/watch?v=ofme2o29ngU&pp=ygUUbW9uZ29kYiBjcmFzaCBjb3Vyc2U%3D)

3. [ ORM ](https://www.youtube.com/watch?v=KthQ0UmBmxE&pp=ygUOd2hhdCBpcyBkYiBPUk0%3D)


`Task`

```md

# Library Management System

The library needs to track its books, members, and who has borrowed what. They have a database with the following tables:

1. books :

    book_id (INTEGER, Primary Key): A unique ID for each book.

    title (TEXT): The title of the book.

    author (TEXT): The author of the book.

    published_year (INTEGER): The year the book was published.

    is_available (BOOLEAN): Whether the book is currently on the shelf (TRUE) or borrowed by someone (FALSE).



2. members :

    member_id (INTEGER, Primary Key): A unique ID for each library member.

    first_name (TEXT): The member's first name.

    last_name (TEXT): The member's last name.

    email (TEXT): The member's email address.


2. borrow_records :

    borrow_id (INTEGER, Primary Key): A unique ID for each borrowing event.

    book_id (INTEGER, Foreign Key): The ID of the borrowed book (links to books table).

    member_id (INTEGER, Foreign Key): The ID of the member who borrowed it (links to members table).

    borrow_date (DATE): The date the book was borrowed.

    return_date (DATE): The date the book was returned. If NULL, the book is still borrowed.


---

1. create the database with its relations.

2. 1. Finding Available Books
"Can you show me a list of all books that are currently available for borrowing? I just need the title and author."

3. Books by a Specific Author
"I need to see all books we have by the author 'J.K. Rowling'."

4. Active Borrows
"Who currently has borrowed books? Show me the member's full name and the title of the book they haven't returned yet."



```


---

### OS Basics

1. [Computer Introduction](https://www.youtube.com/watch?v=2mySUIR9k20&pp=ygUfY29tcHV0ZXIgaGFyZHdhcmUgYmFzaWNzIGFyYWJpY9IHCQmyCQGHKiGM7w%3D%3D)

2. [ Memory  ](https://www.youtube.com/watch?v=rbjbQ957rCo&pp=ygUXaG93IG1lbW9yeSB3b3JrcyBhcmFiaWM%3D)


3. [ Processes Vs Threads ](https://www.youtube.com/watch?v=v8AgQ0xhM6I&pp=ygUbcHJvY2Vzc2VzIHZzIHRocmVhZHMgYXJhYmlj)

4. [ Paralims Vs Concurrency ](https://www.youtube.com/watch?v=mFa8dO96kGM&pp=ygUecGFyYWxpbXMgdnMgY29uY3VycmVuY3kgYXJhYmlj)


`Task` -> write a linkedin post on what have you been understand from this step.

---

### What's Next ?


After you are comfortable with these fundamentals, you are **finally** ready to choose a path. You will find these concepts are the building blocks for everything that follows.

1.  **Pick a Language:** Node.js (JavaScript/TypeScript), Python, Go, Java, C#, Rust, etc.

2.  **Learn its Core Concepts:** Package management, standard library, concurrency model.

3.  **Choose a Framework:** Express.js (Node), Django/Flask (Python), Spring Boot (Java), etc. **Now you'll understand what the framework is doing for you.**

4.  **Build a Simple API:** Create a RESTful API for your blog database project.

5.  **Explore Advanced Topics:** Authentication (OAuth, JWT), API Security, Caching (Redis), Message Queues (RabbitMQ), Containerization (Docker), and eventually System Design.
