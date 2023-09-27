**SQL Statement for** _Users_ **Table**
<p></p><br/>

`CREATE TABLE users(`<br/>
`userName VARCHAR(50) NOT NULL UNIQUE,`<br/>
`email VARCHAR(50) NOT NULL PRIMARY KEY UNIQUE,`<br/>
`password VARCHAR(255) NOT NULL,`<br/>
`dateJoined TIMESTAMP, profile JSON, poster BOOL DEFAULT FALSE,`<br/>
`session VARCHAR(50))`<br/>

**SQL Statement for** _Messages_ **Table**<br/>
 <br/>
`CREATE TABLE messages (`<br/>
`id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,`<br/>
`date TIMESTAMP,`<br/>
`email VARCHAR(50),`<br/>
`message JSON,`<br/>
`FOREIGN KEY (email) REFERENCES users (email) ON DELETE CASCADE)`<br/>

SQL Statement for Comments Table<br/>
<br/>
`CREATE TABLE comments (`<br/>
`id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,`<br/>
`date TIMESTAMP,`<br/>
`email VARCHAR(50),`<br/>
`message_id INT,`<br/>
`comment TEXT,`<br/>
`FOREIGN KEY (email) REFERENCES users (email) ON DELETE CASCADE,`<br/>
`FOREIGN KEY (message_id) REFERENCES messages (id) ON DELETE CASCADE)`<br/>