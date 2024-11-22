This outlines the components in a simple Tic Tac Toe game. It uses Mermaid for class diagrams, which can be edited [here](https://mermaid.live/edit).

## Overview

```mermaid
flowchart LR
    subgraph End User
        Browser
    end

    subgraph SQL Server
        Database[(Database)]
    end

    subgraph Static Web App
        API[[Data API]]
        MLService((ML API))
        Client[Game]
    end

    Browser <-->|HTTP| Client
    Client <-->|HTTP<br/>JSON| API
    Client -->|Game<br/>State| MLService
    MLService -->|Next<br/>Move| Client
    API -->|TSQL| Database
    

```

## Code structure

This diagram explains the basic layout of the code from a Class View point of view. 

```mermaid
classDiagram
    GameBoard <|-- TicTacToeGame
    Player <|-- HumanPlayer
    Player <|-- AIPlayer

    class GameBoard {
      +String[][] board
      +bool checkWin()
      +bool isFull()
      +void resetBoard()
      +void displayBoard()
    }

    class TicTacToeGame {
      +Player player1
      +Player player2
      +GameBoard gameBoard
      +void startGame()
      +void switchTurns()
      +bool isGameOver()
    }

    class Player {
      +String symbol
      +makeMove()
    }

    class HumanPlayer {
      +makeMove()
    }

    class AIPlayer {
      +makeMove()
    }
```

## Authentication Flow

This shows the basic authentication flow when a user attempts to log in. 

```mermaid
sequenceDiagram
    User->>+AuthSystem: Attempt Login by Account
       critical User Login
       AuthSystem->>+AuthSystem: Check if User is Remembered
       option User is Remembered
           AuthSystem-->>-User: Auto-login
       option User is Not Remembered
           AuthSystem-->>User: Request Username and Password
           User->>+AuthSystem: Submit Credentials
           AuthSystem->>+Database: Validate Credentials
           Database-->>-AuthSystem: Valid/Invalid Response
           alt Credentials are Valid
               AuthSystem-->>-User: Grant Access
           else Credentials are Invalid
               AuthSystem-->>-User: Deny Access (Show Invalid Error)
           end
    end
```