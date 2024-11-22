In this application we are using SQL Server. 

## Data Model

This data model is a sample representing the structure of the Tic Tac Toe game. It uses Mermaid syntax documented [here](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) and edited [here](https://mermaid.live/edit).
### Latest Data Model
```mermaid
erDiagram
    Player {
        int Id "Primary Key, Auto-increment"
        varchar Name "Player's Name"
        datetime Created "Account Creation Date"
        varchar _username "Unique Username"
        varchar _password "Player's Password"
    }

    Game {
        int Id "Primary Key, Auto-increment"
        datetime Started "Game Start Time"
        datetime Ended "Game End Time"
        bit AiCharacter "AI or Human (0/1)"
        int PlayerId "Foreign Key to Player(Id)"
        varchar PlayerCharacter "Foreign Key to Character(CharacterName)"
        char GameWinner "Winner ('X', 'O', '-')"
        varchar GameMode "Game Mode"
        int GameScore "Score of the Game"
    }

    Board {
        int Id "Primary Key, Auto-increment"
        char BoardWinner "Winner of the Board ('X', 'O', '-')"
    }

    Character {
        varchar CharacterName "Primary Key, Character ('X', 'O')"
    }

    Game_Board {
        int GameId "Composite Primary Key, Foreign Key to Game(Id)"
        int BoardId "Composite Primary Key, Foreign Key to Board(Id)"
    }

    Player ||--o{ Game : "plays"
    Game ||--|| Character : "uses"
    Game ||--o{ Board : "contains"
    Board ||--|| Character : "can be won by"
    Game_Board ||--|| Game : "links"
    Game_Board ||--|| Board : "links"
```
### Views
```mermaid
erDiagram
    GameBoardDetail {
        int GameId "Foreign Key to Game(Id)"
        int BoardId "Foreign Key to Board(Id)"
        char BoardWinner "Winner of the Board ('X', 'O', '-')"
    }

    GameDetail {
        int GameId "Foreign Key to Game(Id)"
        varchar PlayerName "Name of the Player"
        varchar PlayerCharacter "Player's Chosen Character"
        bit AiCharacter "AI or Human (0/1)"
        varchar GameMode "Mode of the Game"
        datetime Started "Game Start Time"
        datetime Ended "Game End Time"
        char GameWinner "Winner ('X', 'O', '-')"
        int GameScore "Score of the Game"
    }

    PlayerWinRate {
        int PlayerId "Foreign Key to Player(Id)"
        varchar PlayerName "Name of the Player"
        varchar GameMode "Mode of the Game"
        int TotalGamesInMode "Number of Games Played in Mode"
        int WinsInMode "Number of Wins in Mode"
        float WinRateInMode "Win Rate in Mode (%)"
        int TotalGames "Total Number of Games Played"
        int TotalWins "Total Number of Wins"
        float OverallWinRate "Overall Win Rate (%)"
    }

    Player {
        int Id "Primary Key, Auto-increment"
        varchar Name "Player's Name"
    }

    Game {
        int Id "Primary Key, Auto-increment"
        varchar GameMode "Mode of the Game"
    }

    Board {
        int Id "Primary Key, Auto-increment"
        char BoardWinner "Winner of the Board ('X', 'O', '-')"
    }

    Game_Board {
        int GameId "Composite Primary Key, Foreign Key to Game(Id)"
        int BoardId "Composite Primary Key, Foreign Key to Board(Id)"
    }

    GameBoardDetail ||--o{ Game : "Based On"
    GameBoardDetail ||--o{ Board : "Based On"
    GameBoardDetail ||--o{ Game_Board : "Based On"

    GameDetail ||--o{ Game : "Based On"
    GameDetail ||--o{ Player : "Based On"

    PlayerWinRate ||--o{ Player : "Based On"
    PlayerWinRate ||--o{ Game : "Based On"

```
### Class diagram for Data Model
```mermaid
classDiagram
    class Player {
        +int Id
        +string Name
        +datetime Created
        -string _username
        -string _password
    }

    class Game {
        +int Id
        +datetime Started
        +datetime Ended
        +bool AiCharacter
        +int PlayerId
        +string PlayerCharacter
        +char GameWinner
        +string GameMode
        +int GameScore
    }

    class Board {
        +int Id
        +char BoardWinner
    }

    class Character {
        +string CharacterName
    }

    class Game_Board {
        +int GameId
        +int BoardId
    }

    Player --> Game
    Game --> Character
    Game --> Board
    Board --> Character
    Game_Board --> Game
    Game_Board --> Board
```
### Class Diagram for Views
```mermaid
classDiagram
    class GameBoardDetail {
        +int GameId
        +int BoardId
        +char BoardWinner
    }

    class GameDetail {
        +int GameId
        +string PlayerName
        +string PlayerCharacter
        +bool AiCharacter
        +string GameMode
        +datetime Started
        +datetime Ended
        +char GameWinner
        +int GameScore
    }

    class PlayerWinRate {
        +int PlayerId
        +string PlayerName
        +string GameMode
        +int TotalGamesInMode
        +int WinsInMode
        +float WinRateInMode
        +int TotalGames
        +int TotalWins
        +float OverallWinRate
    }

    GameBoardDetail --> Game
    GameBoardDetail --> Board
    GameBoardDetail --> Game_Board

    GameDetail --> Game
    GameDetail --> Player

    PlayerWinRate --> Player
    PlayerWinRate --> Game

```
### Old Data Model
```mermaid
classDiagram
    Character <|-- Board
    Character <|-- Game
    Player <|-- Game
    Game <|-- GameBoard
    Board <|-- GameBoard
    AuditOperation <|-- PlayerAudit
    Board : int id
    Board : datetime Started
    Board : datetime Ended
    Board: char BoardWinner
    Board: cells 1-9

    class Character{
      char Character
    }
    class Game{
        int	id
        datetime	Started
        datetime	Ended
        tinyint	NextBoard
        char	Next Player
        char	AiCharacter
        int	PlayerId
        char	PlayerCharacter
        char	GameWinner
    }
    class Player{
      int id (key)
        varchar(150)	OauthID
        varchar(150)	Name
        datetime	Created
        varchar(150)	_username
        varchar(150)	_password
int             cumulative_score


    }

    class GameBoard {
        int Gameid
        int Boardid
        tinyint Position
    }

    class PlayerAudit{
        datetime	Date
int	Playerid
int	Operationid

    }

    class AuditOperation{
        int id (key)
        varchar(50) name
    }
```
## Entity description

### Player
| Column         | Description                              |
|-|-|
| Player.id      | Unique identifier for each player                |
| Player.Oauthid | Unique open authentication identifier for the player   |
| Player.Name    | The name of the player                      |
| Player.Created | Timestamp when the player account was created       |
| Player._username | The username the player used for login    |
| Player._password | The password the player used for login    |

### Player_Audit
| Column         | Description                          |
|-|-|
| Player_Audit.Date    | Timestamp when the audit record occurred |
| Player_Audit.Playerid | Unique identifier for the player being audited |
| Player_Audit.Operationid | The operation being audited |

### Audit_Operation
| Column         | Description                                   |
|-|-|
| Audit_Operation.id      | Unique identifier for each operation |
| Audit_Operation.Name    | Name of the operation                |

### Game
| Column         | Description                                  |
|-|-|
| Game.id        | Unique identifier for each game              |
| Game.Started   | Timestamp when the game started              |
| Game.Ended     | Timestamp when the game ended                |
| Game.NextBoard | The Ultimate Tic Tac Toe board where the next move will be made   |
| Game.NextPlayer | The character of next player (eg."X", "O")  |
| Game.AiCharacter | AI player’s character in the game          |
| Game.Playerid  | Unique identifier for the human player       |
| Game.PlayerCharacter | Human player’s character in the game   |
| Game.GameWinner | The final winner of the game (eg."X", "O", "C")                  |

### Board
| Column         | Description                                |
|-|-|
| Board.id       | Unique identifier for the Ultimate Tic Tac Toe board   |
| Board.Started  |  |
| Board.Ended    |   |
| Board.BoardWinner | The board winner of the game (eg."X", "O", "C")|
| Board.Cell1 | The content of cell 1 |
| Board.Cell2 | The content of cell 2 |
| Board.Cell3 | The content of cell 3 |
| Board.Cell4 | The content of cell 4 |
| Board.Cell5 | The content of cell 5 |
| Board.Cell6 | The content of cell 6 |
| Board.Cell7 | The content of cell 7 |
| Board.Cell8 | The content of cell 8 |
| Board.Cell9 | The content of cell 9 |

### Characters
| Column         | Description                                |
|-|-|
| Characters.Character | The in-game character for the player  |

### Game_Board
| Column         | Description                                |
|-|-|
| Game_Board.Gameid  | Unique identifier for each game  |
| Game_Board.Boardid | Unique identifier for the Ultimate Tic Tac Toe board  |
| Game_Board.Position | The position on the Ultimate Tic Tac Toe board where the move was made  |
