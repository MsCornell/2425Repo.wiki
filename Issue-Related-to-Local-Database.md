First way:
Git Pull the latest branch
Modify the Player.sql under Database tables(You can find it in the VSC extension Database Projects) using the following codes(you can either comment out code in the file or just delete it for now):
CREATE TABLE Player
(
    Id INT PRIMARY KEY IDENTITY(1,1) UNIQUE,
    Name VARCHAR(150) NOT NULL,
    Created DATETIME DEFAULT GETDATE(),
    _username VARCHAR(150) NOT NULL UNIQUE,
    _password VARCHAR(150) NOT NULL
); 
This is our old version database schema
4. Modify the Script.PostDeployment.sql, comment out all the codes, then paste
    DELETE FROM Game_Board;
    DELETE FROM Game;
    DELETE FROM Board;
    DELETE FROM Player;
5. Build and publish to your local DB

6. Delete what you’ve done at step 3 when you are in step 6. Paste the following code to Player.sql:
CREATE TABLE Player
(
    Id INT PRIMARY KEY IDENTITY(1,1) UNIQUE,
    Name VARCHAR(150) NOT NULL UNIQUE,
    Created DATETIME DEFAULT GETDATE(),
    Email VARCHAR(150) NOT NULL UNIQUE,
    _password VARCHAR(150) NOT NULL
);
7. Delete the step 4 codes, then comment back what you have commended out at step 4

8. Build and publish to your local DB

Second way:

Just delete everything involved in your local DB(like a docker container) and rebuild and publish a new local DB.



