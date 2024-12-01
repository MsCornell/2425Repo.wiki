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
```mermaid
classDiagram
    direction TB

    class GameInfo {
        -Dictionary~BoardIndex, BoardInfo~ boards
        -HttpClient httpClient
        -GameResult winner
        -Players NextPlayer
        -BoardIndex[] NextBoards
        +event EventHandler~GameResult~ WinnerChanged
        +GameResult Winner
        +void Play(BoardIndex boardIndex, CellIndex cellIndex)
        +bool CanPlay(BoardIndex boardIndex, CellIndex cellIndex)
        +BoardInfo GetBoard(BoardIndex boardIndex)
        +BoardIndex[] Boards(GameResult? gameResult = null)
        +async Task SendBoardStateToFunctionAsync(Dictionary~string, string~ boardState)
    }

    class BoardInfo {
        -Dictionary~CellIndex, CellInfo~ cells
        -HttpClient http
        -GameResult winner
        +event EventHandler~GameResult~ WinnerChanged
        +GameResult Winner
        +void Play(CellIndex cellIndex, Players player)
        +bool CanPlay(CellIndex cellIndex)
        +CellInfo GetCell(CellIndex cellIndex)
    }

    class CellInfo {
        +CellValue Value
        +string ImageName
        +event EventHandler ValueChanged
    }

    class GameResult {
        <<enumeration>>
        X
        O
        Cat
        InProgress
        Unknown
        XWins
        OWins
    }

    class CellValue {
        <<enumeration>>
        Blank
        X
        O
    }

    class Players {
        <<enumeration>>
        X
        O
        Cat
    }

    class CellIndex {
        <<enumeration>>
        Cell1
        Cell2
        Cell3
        Cell4
        Cell5
        Cell6
        Cell7
        Cell8
        Cell9
    }

    class BoardIndex {
        <<enumeration>>
        Board1
        Board2
        Board3
        Board4
        Board5
        Board6
        Board7
        Board8
        Board9
    }

    GameInfo --> BoardInfo : manages
    BoardInfo --> CellInfo : contains
    CellInfo --> CellValue : uses
    GameInfo --> GameResult : determines
    BoardInfo --> GameResult : determines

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