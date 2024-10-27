This page is for UI/UX mock ups.

A simple user flow.

```mermaid
---
title: Create User
---
flowchart LR
    start([Start]) --> Q{New User?}
    Q -->|Yes| SignUp[Sign Up]
    Q -->|No| LogIn[Log In]
    SignUp --> LogIn
    LogIn --> stop([Stop])
```

```mermaid
---
title: Existing User
---
flowchart LR
    start([Start]) --> Q1{Remember?}
    Q1 -->|Yes| Home[Home]
    Q1 -->|No| LogIn[Log In]
    LogIn[Log In] --> Q2{Success?}
    Q2 -->|Yes| Home[Home]
    Q2 -->|No| LogIn[Log In]
    Home --> stop([Stop])
```

```mermaid
---
title: User Sign Up
---
flowchart LR
    start([Start]) --> Q1{Sign Up Method}
    Q2{Success?}
    stop([Stop])
    Q1 -->|Sign Up by Email| Q2
    Q1 -->|Sign Up by Google Account| Q2
    Q1 -->|Sign Up by Microsoft Account| Q2
    Q2 --> |Yes| stop
    Q2 --> |No| Q1
```

```mermaid
---
title: Reset Password
---
flowchart LR
    start([Start]) --> RbyE[Reset by Email]
    RbyE --> ENP[Enter New Password]
    ENP --> stop([Stop])
```

```mermaid
---
title: Play Game
---
flowchart LR
    start([Start]) --> Setup[Setup Game]
    Setup --> Play[Play]
    Play --> Q1{Play Again?}
    Q1 -->|Yes| Setup
    Q1 -->|No| Leaderboard[Leaderboard]
    Leaderboard --> stop([Stop])
```

```mermaid
---
title: Select Game Model 
---
flowchart LR
    start([Start]) --> Q1{Game Model}
    Q1 -->|Play with Human| PlayGame[Play the Game with Other Player]
    Q1 -->|Play with AI| Q2{Difficulty?}
    Q2 -->|Easy| EasyGame[Play the Game with Easy AI]
    Q2 -->|Medium| MediumGame[Play the Game with Medium AI]
    Q2 -->|Hard| HardGame[Play the Game with Hard AI]
    PlayGame --> stop([Stop])
    EasyGame --> stop([Stop])
    MediumGame --> stop([Stop])
    HardGame --> stop([Stop])
```

## Overview: Parts of the UI

Show things like where the navigation is, where error messages appear, if things collapse or not. 
We do not have these so far, but may have afterwards.

## Overview: Color palette

Choose your colors thoughtfully at [coolers](https://coolors.co/palette/e63946-f1faee-a8dadc-457b9d-1d3557)
![coolors](https://github.com/user-attachments/assets/beb1854c-bdef-4678-845b-bc8388788708)

## Overview: Assets

Please include the fonts you want to use, the thickness of the lines, whether you have a CSS package in mind, etc. 

## Page: Starter
<img width="311" alt="starter" src="https://github.com/user-attachments/assets/f01d3ea4-2f6c-4dc1-a346-0b588ef1f6be">


## Page: Sign Up Account

<img width="311" height = "570" alt="signup" src="https://github.com/user-attachments/assets/e14ca535-7eba-429f-a8e0-cfa00789fb0b">
<img width="311" alt="sign up with email" src="https://github.com/user-attachments/assets/5ff28b49-7f0f-4753-8355-a3946dd66703">


## Page: User Login

<img width="311" height = "405" alt="lgin" src="https://github.com/user-attachments/assets/86cbfea3-ed37-43d6-afec-d3f4ac08b22f">
<img width="311" alt="main" src="https://github.com/user-attachments/assets/287ace92-2d98-477c-9641-2864e30db9c5">

## Page: Reset Password
<img width="596" alt="resetpwd" src="https://github.com/user-attachments/assets/99374018-6afc-4c2d-8921-c14271aa4839">

## Page: Start Game

![2 drawio](https://github.com/user-attachments/assets/ec7bac8d-bed4-43a9-a4d1-54301c51b336)

## Page: Play Game

![3 drawio](https://github.com/user-attachments/assets/414c17dd-a6d0-4312-b983-d4dccdf200ee)
<img height = "700" width="500" alt="gameui" src="https://github.com/user-attachments/assets/04dc0482-a4dc-4818-baad-e680b4849af9">


## Page: Leaderboard
![1 drawio](https://github.com/user-attachments/assets/bf673cb0-e615-466d-994c-5891ae7073fb)

<img width="283" alt="LEADERBOARD" src="https://github.com/user-attachments/assets/dacd65ec-e82f-4e6f-9715-1d32b33c7a3f">

> Are there other pages you should include?

Wireframes can easily be [made at draw.io](https://app.diagrams.net/?libs=general;mockups#)

> Remember that wire frames are intended to guide the UI development, not dictate it. If you want pixel-perfect reproduction, wireframes are the wrong tool - you need to create interactive mockups, but avoid this if you can because it can make development slow down.