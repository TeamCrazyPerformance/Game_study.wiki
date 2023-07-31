# Command Pattern

Command Pattern

- Encapsulate a request as an object
    - A Command is a reified method call - (thingify ), method call wrapped in an object command
- sounds similar like callback, first-class function, function pointer, colsure or partially applied function
- commands are an object-oriented replacement for callbacks

Configuring Input

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5e11f5d1-d90b-4fa4-bea4-c443d52dc092/Untitled.png)

- It is hard wired - but many games let user configure it — to do it, wee need to turn those direct calls (jump fireGun …) into something that we can swap out - so we need an object that we can use to represent a game action → command pattern
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d78e8f8-0d8d-4869-9045-a47cf6d006b3/Untitled.png)
    

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/10c7e11d-bbd1-4a2b-aa0d-a3243e9491dc/Untitled.png)

- 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d9041fba-ef8f-4ea5-9cd1-ffda18feeba7/Untitled.png)

Directions for Actors

- but it doesn’t give direction - we dont want to couple the player character. to solve this issue, we will pass in the object that we want to order around:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/874d619c-829e-4e1e-a4f8-dc643c1c7090/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9b7ad549-cad3-406b-8134-af487f1455dc/Untitled.png)
    

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a75d1c49-454b-4858-9902-56da609d477a/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b35e893c-d8bf-44f3-8d98-acce0b081376/Untitled.png)

- Not only user, these can be used to AIs in the games,

Encapsulate a request as an object, letting users parameterize client with dirrerent requests, queue or log requests, and support undoable operations….(Gang of Four)

A Command is a reified method call - (thingify ), method call wrapped in an object

Command - 객체화된 매서드 콜