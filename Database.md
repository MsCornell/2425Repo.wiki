In this application we are using SQL Server. 

## Data Model

This data model is a sample representing the structure of the Tic Tac Toe game. It uses Mermaid syntax documented [here](https://mermaid.js.org/syntax/entityRelationshipDiagram.html) and edited [here](https://mermaid.live/edit).

![image](https://github.com/user-attachments/assets/b13f10d1-2dcb-4edb-9784-f396ff8908f6)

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
|Column|Description|
|-|-|
|Player.PlayerId|Unique identifier for the player|
|Player.PlayerName|The name of the player|
|Player.TotalWins|The number of games the player has won|
|Player.TotalLosses|The number of games the player has lost|

### Player
| Column         | Description                                |
|-|-|
| Player.id      | Unique identifier for the player            |
| Player.OauthID | External authentication ID for the player   |
| Player.Name    | The name of the player                      |
| Player.Created | Date and time when the player was created   |
| Player._username | The username used for login                |
| Player._password | The password used for login (hashed)       |

### Game
|Column|Description|
|-|-|
|Game.GameId|Unique identifier for each game|
|Game.Status|The current status of the game (e.g., "InProgress", "Completed")|
|Game.StartTime|Timestamp when the game started|
|Game.EndTime|Timestamp when the game ended|

### Move
|Column|Description|
|-|-|
|Move.MoveId|Unique identifier for each move|
|Move.PlayerId|The player who made the move|
|Move.Position|The position on the Tic Tac Toe board (1-9) where the move was made|
|Move.MoveTime|Timestamp when the move was made|