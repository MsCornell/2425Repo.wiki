# Architecture

This outlines the components in a simple Tic Tac Toe game. It uses Mermaid for class diagrams, which can be edited [here](https://mermaid.live/edit).

## Overview

```mermaid
flowchart TD
    subgraph Backend
        Database[(Database)]
        API[[API]]
    end

    subgraph Machine Learning
        MLService((ML Service))
    end

    subgraph Frontend
        Client[Client Application]
    end

    subgraph Back Office
        ReportingClient[Reporting Client]
    end

    Client <-->|Data| API
    API <--> Database
    MLService <-->|Play| Client
    MLService <--> Database
    API -->|Query| ReportingClient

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
    alt Play as Guest
   User->>+AuthSystem: Attempt Login by Guest
   AuthSystem-->>-User: Grant Access
   else Play as Login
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
   end
```