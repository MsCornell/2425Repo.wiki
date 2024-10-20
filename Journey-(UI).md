This page is for UI/UX mock ups.

A simple user flow.

```mermaid
flowchart LR
    Start[Sign Up] --> LogIn[Log In]
    LogIn --> StartGame[Start a Game]
    StartGame --> PlayGameHuman[Play a Game with Human]
    StartGame --> PlayGameAI[Play a Game with AI]
    PlayGameHuman --> EndGame[End the Game]
    PlayGameAI --> EndGame[End the Game]
    EndGame --> ReviewLeaderboard[Review Leaderboard]
    EndGame --> Quit[Quit/Sign Out]
    EndGame --> StartGame
    ReviewLeaderboard --> StartGame[Start a New Game]
```

## Overview: Parts of the UI

Show things like where the navigation is, where error messages appear, if things collapse or not. 

## Overview: Color palette

Choose your colors thoughtfully at [coolers](https://coolors.co/palette/e63946-f1faee-a8dadc-457b9d-1d3557)
![coolors](https://github.com/user-attachments/assets/beb1854c-bdef-4678-845b-bc8388788708)

## Overview: Assets

Include fonts you want to use, thickness of lines, if you have a CSS package in mind, etc. 

## Page: User Login

Provide a wireframe

## Page: Start Game

Provide a wireframe

## Page: Play Game

Provide a wireframe

## Page: Leaderboard

Provide a wireframe

> Are there other pages you should include?

Wireframes can easily be [made at draw.io](https://app.diagrams.net/?libs=general;mockups#)

![1 drawio](https://github.com/user-attachments/assets/bf673cb0-e615-466d-994c-5891ae7073fb)

> Remember that wire frames are intended to guide the UI development, not dictate it. If you want pixel-perfect reproduction, wireframes are the wrong tool - you need to create interactive mockups, but avoid this if you can because it can make development slow down.