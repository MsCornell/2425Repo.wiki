This page is for UI/UX mock ups.

A simple user flow.

```mermaid
---
title: Overview
---
flowchart LR
    %% Start Point
    start([Start]) --> Q1{What do you want to do?}
    Q1 -->|Log In| LogIn[Log In]
    Q1 -->|Create an Account| SignUp[Sign Up]
    Q1 -->|Later| start

    %% Login & Signup Flow
    SignUp --> LogIn
    LogIn --> Q2{Remember Me?}
    Q2 -->|Yes| Q3{Login Success?}
    Q2 -->|No| EnterCredentials[Enter Credentials]
    EnterCredentials --> Q3
    Q3 -->|Yes| Home[Home]
    Q3 -->|No| ResetOption[Reset Password?]

    ResetOption -->|Yes| ResetPasswordFlow
    ResetOption -->|No| LogIn

    %% Reset Password Flow
    subgraph ResetPasswordFlow [Reset Password Flow]
        ResetStart([Reset Password]) --> RbyEmail[Reset by Email]
        RbyEmail --> EnterNewPassword[Enter New Password]
        EnterNewPassword --> LogIn
    end

    %% Home Navigation
    Home --> PlayGame[Play Game]
    Home --> Leaderboard[Leaderboard]
    Home --> Profile[Profile]

    %% Play Game Flow
    PlayGame --> Q4{Game Mode?}
    Q4 -->|Single Player| SinglePlayer[Single Player]
    Q4 -->|Local Multiplayer| LocalMultiplayer[Local Multiplayer]
    Q4 -->|Online Multiplayer| OnlineMultiplayer[Online Multiplayer]

    %% Single Player Mode
    SinglePlayer --> Q5{AI Difficulty?}
    Q5 -->|Easy| EasyAI[Play with Easy AI]
    Q5 -->|Medium| MediumAI[Play with Medium AI]
    Q5 -->|Hard| HardAI[Play with Hard AI]
    EasyAI --> GameEnd[Game End]
    MediumAI --> GameEnd
    HardAI --> GameEnd

    %% Local Multiplayer Mode
    LocalMultiplayer --> StartLocalGame[Start Local Multiplayer Game]
    StartLocalGame --> GameEnd

    %% Online Multiplayer Mode
    OnlineMultiplayer --> Matchmaking[Matchmaking]
    Matchmaking --> StartOnlineGame[Start Online Multiplayer Game]
    StartOnlineGame --> GameEnd

    GameEnd --> Q6{Play Again?}
    Q6 -->|Yes| PlayGame
    Q6 -->|No| ReturnHome1[Back to Home]

    %% Leaderboard Flow
    Leaderboard --> Q7{View Ranking for?}
    Q7 -->|Single Player| SPLeaderboard[Single Player Leaderboard]
    Q7 -->|Local Multiplayer| LMLeaderboard[Local Multiplayer Leaderboard]
    Q7 -->|Online Multiplayer| OMLeaderboard[Online Multiplayer Leaderboard]
    SPLeaderboard --> ReturnHome2[Back to Home]
    LMLeaderboard --> ReturnHome2
    OMLeaderboard --> ReturnHome2

    %% Profile Flow
    Profile --> ViewProfile[View Profile Details]
    Profile --> EditProfile[Edit Profile]
    EditProfile --> ProfileUpdated{Profile Updated?}
    ProfileUpdated -->|Yes| ReturnHome3[Back to Home]
    ProfileUpdated -->|No| EditProfile

    %% Return Points
    ReturnHome1 --> Home
    ReturnHome2 --> Home
    ReturnHome3 --> Home

    %% End Point
    Home --> stop([Stop])
```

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
    Q1 -->|Input Username, Email and Password| Q2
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
    start([Start]) --> Q1{Game Mode}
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

## Overview: Design tools

We used Figma and paper prototype as our primary design tools. Canva is used to create unique icons and logos for our product.
![Color Font](https://github.com/user-attachments/assets/647c71c0-718d-4068-9c9e-9f5e5a77aa3d)
<img width="1508" alt="截屏2024-11-22 下午5 32 18" src="https://github.com/user-attachments/assets/3d45616f-5523-4d5b-844b-918b2959767a">


## Overview: Color palette

Choose your colors thoughtfully at [coolers](https://coolors.co/palette/e63946-f1faee-a8dadc-457b9d-1d3557)
![color palatte](https://github.com/user-attachments/assets/e737b711-f3dc-4805-9929-0d8e6f705b54)


## Overview: Assets

Please include the fonts you want to use, the thickness of the lines, whether you have a CSS package in mind, etc. 

Font-family: 'Quicksand', sans-serif (https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Jost:wght@500&display=swap)

## Overview: UI Component

Show things like where the navigation is, where error messages appear, if things collapse or not. 
We do not have these so far, but may have afterwards.
### Navigation Bar
<img width="1508" alt="截屏2024-11-22 下午5 32 18" src="https://github.com/user-attachments/assets/3d45616f-5523-4d5b-844b-918b2959767a">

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

## Page: Main Page
<img width="1509" alt="截屏2024-11-22 下午5 38 54" src="https://github.com/user-attachments/assets/1b4a7c35-2b4e-4c80-99f2-fc59862745db">

## Page: Start Game

<img width="1512" alt="截屏2024-11-22 下午5 39 30" src="https://github.com/user-attachments/assets/ac6fa395-fd6a-4dbd-92e6-7b4218501e68">

## Page: Play Game

<img width="1512" alt="截屏2024-11-22 下午5 40 18" src="https://github.com/user-attachments/assets/d87d8042-dff1-4944-9dbf-1c6a2a3c0338">


## Page: Leaderboard
<img width="1512" alt="截屏2024-11-22 下午5 41 23" src="https://github.com/user-attachments/assets/b86de37f-cc85-44fd-81f0-53dd9b8e000c">
<img width="1510" alt="截屏2024-11-22 下午5 41 42" src="https://github.com/user-attachments/assets/6c01d06a-4032-4228-8e60-32634c5825fc">
<img width="1512" alt="截屏2024-11-22 下午5 41 57" src="https://github.com/user-attachments/assets/f5abf612-dd76-495d-a38c-d852b07bc84f">

## Page: Profile
<img width="1511" alt="截屏2024-11-22 下午5 43 52" src="https://github.com/user-attachments/assets/33981c9f-4961-4673-96d5-1ffe4e44378a">
<img width="1512" alt="截屏2024-11-22 下午5 44 01" src="https://github.com/user-attachments/assets/b568dc02-fbee-4b20-96f9-86de89064c6d">

> Are there other pages you should include?

Wireframes can easily be [made at draw.io](https://app.diagrams.net/?libs=general;mockups#)

> Remember that wire frames are intended to guide the UI development, not dictate it. If you want pixel-perfect reproduction, wireframes are the wrong tool - you need to create interactive mockups, but avoid this if you can because it can make development slow down.