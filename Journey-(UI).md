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
![tool](https://github.com/user-attachments/assets/7a0ba453-222f-4f44-99cd-4d88f05e2025)


## Overview: Color palette

Choose your colors thoughtfully at [coolers](https://coolors.co/palette/e63946-f1faee-a8dadc-457b9d-1d3557)
![color palatte](https://github.com/user-attachments/assets/e737b711-f3dc-4805-9929-0d8e6f705b54)


## Overview: Assets

Please include the fonts you want to use, the thickness of the lines, whether you have a CSS package in mind, etc. 
![Color Font](https://github.com/user-attachments/assets/9eea4a67-b516-4faa-a962-bd2c4e89deba)


## Overview: UI Component

Show things like where the navigation is, where error messages appear, if things collapse or not. 
We do not have these so far, but may have afterwards.
### Navigation Bar
<img width="1508" alt="截屏2024-11-22 下午5 32 18" src="https://github.com/user-attachments/assets/3d45616f-5523-4d5b-844b-918b2959767a">


## Page: Login & Sign up System

![loginsignup](https://github.com/user-attachments/assets/acc51804-5aef-4a24-aaf2-58bbeab0542f)

### Start page

![Start](https://github.com/user-attachments/assets/6d1da729-15d0-4599-9b53-31e527cc06ab)
![LoginBox](https://github.com/user-attachments/assets/e4ff377b-b4cc-4762-9c69-f62f5190839c)

### Create an account

![Signup1](https://github.com/user-attachments/assets/4188dcc8-29fe-4931-ab9b-e8d1b8d383ce)
![Signup2](https://github.com/user-attachments/assets/94bfef6e-2701-49df-86b7-49bde3e3543c)


### User Login

![Login](https://github.com/user-attachments/assets/88ac4cc1-45ed-4eee-b0a7-66f74710f303)

### Reset Password
![Reset](https://github.com/user-attachments/assets/24a99d74-05ee-4240-9097-ea451c053054)


## Page: Home
![Home](https://github.com/user-attachments/assets/8474be4a-7006-40d6-94dc-6cb42ce94840)
![home](https://github.com/user-attachments/assets/09deffb4-1be6-4069-a96c-d2af0132feb7)


## Page: Start Game
![StartGame](https://github.com/user-attachments/assets/d683bce3-7cf1-4f6c-a7c2-87fd22bf12d7)
![game](https://github.com/user-attachments/assets/b53d4d0e-6024-4cae-90d3-ed775019018c)


## Page: Play Game
![gameboard1](https://github.com/user-attachments/assets/dd79791a-a9a5-48b1-858e-84ecdf44b201)
![gameboard2](https://github.com/user-attachments/assets/fa6e1bb1-93fd-48dc-9e96-490cd9ee32eb)
![gameboard3](https://github.com/user-attachments/assets/6a48bc6c-3a57-4608-8c86-207bcb20be39)


## Page: Leaderboard
![Leaderboard](https://github.com/user-attachments/assets/1e429e91-3b15-41cf-846f-6a428f3d9b44)
![leaderboard](https://github.com/user-attachments/assets/0f439ce7-2d28-4aa2-a005-0b935181c5d6)


## Page: Profile
![Profile1](https://github.com/user-attachments/assets/5c571141-3f83-49b1-a82a-2a15bac372eb)
![Profile2](https://github.com/user-attachments/assets/2a4df8d1-b609-43d8-a66e-6da4825485c6)
![profile](https://github.com/user-attachments/assets/b240f026-9c3e-47ad-ab7d-fd567978980a)


> Are there other pages you should include?

Wireframes can easily be [made at draw.io](https://app.diagrams.net/?libs=general;mockups#)

> Remember that wire frames are intended to guide the UI development, not dictate it. If you want pixel-perfect reproduction, wireframes are the wrong tool - you need to create interactive mockups, but avoid this if you can because it can make development slow down.