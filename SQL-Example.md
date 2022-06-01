```sql
DROP TABLE `Thread`;
DROP TABLE `User`;

CREATE TABLE `User`(
	id INTEGER PRIMARY KEY NOT NULL,
 	username varchar(50) NOT NULL
);

CREATE TABLE `Thread`(
	id INTEGER PRIMARY KEY NOT NULL,
	content TEXT NOT NULL,
	likes INTEGER NOT NULL DEFAULT 0,
	thread_id INTEGER NOT NULL,
	parent_thread_id INTEGER DEFAULT NULL,
	user_id INTEGER NOT NULL,
	FOREIGN KEY (parent_thread_id) REFERENCES `Thread`(id),
	FOREIGN KEY (user_id) REFERENCES `User`(id)
);

INSERT INTO `User` (username) VALUES ("User1"), ("User2"), ("User3"), ("User4");

INSERT INTO `Thread` (content, likes, thread_id, parent_thread_id, user_id) VALUES
("Thread 1.0 : Hello World!", 5, 1, NULL, 1),					-- id 1
("Thread 1.1 : Omegle in the sauce!", 9, 1, 1, 1),				-- id 2
("Thread 1.2 : Twitter buyout by Elon Musk", 7, 1, 2, 1),		        -- id 3
("Thread 2.0 : League of legends is fun lol", 12, 2, NULL, 2),			-- id 4
("Thread 2.1 : Jungle is the best role", 60, 2, 5, 2),				-- id 5
("Thread 3.0 : ADC, what a wonderful place to play", 3, 3, NULL, 3),	        -- id 6

("Comment 1.0 : Let's start coding", 9, 4, 1, 4),				-- id 7
("Comment 1.0 : How are you doing?", 4, 5, 1, 3),				-- id 8
("Comment 1.1 : Don't worry, be happy", 33, 6, 2, 2),				-- id 9
("Comment 2.1 : Yeah but it's quite hard to play", 45, 7, 5, 3),		-- id 10

("Comment 1.0.0 : This is comment of comment", 42, 8, 7, 1);			-- id 11

-- Pour récupérer les threads "parent" avec le nombre de thread lié --
SELECT
	*,
	(
		SELECT COUNT(t2.id) - 1 FROM `Thread` AS t2 WHERE t2.thread_id = t.thread_id
	) AS nb_threads
FROM `Thread` as t
WHERE parent_thread_id IS NULL;

-- Pour récupérer tous les threads avec le nombre de commentaires --
SELECT 
	*,
	(
		SELECT COUNT(t2.id) as nb_commend FROM `Thread` as t2 WHERE t2.parent_thread_id = t.id AND t2.thread_id <> t.id
	) as nb_comments
FROM `Thread` as t;

-- Pour récupérer les threads lié à un thread "parent" --
SELECT *
FROM `Thread`
WHERE thread_id = 1;

-- Pour récupérer les threads lié à un thread "parent" (id 1) sauf le parent --
SELECT *
FROM `Thread`
WHERE thread_id = 1 AND parent_thread_id NOT NULL;

-- Pour récupérer tous les commentaires d'un thread (id 1) --
SELECT *
FROM `Thread`
WHERE parent_thread_id = 1 AND thread_id <> 1;
```