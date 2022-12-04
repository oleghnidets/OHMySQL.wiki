Have you ever wished to have some _remote storage_ but you don't have time/knowledge for a back-end? Do you know the SQL?
If yes then you should continue reading.

Some time ago I tried to implement my own app (client-server) but I couldn't write my own back-end. So I was trying to find a solution. And I came up with remote MySQL database hosting.

The following diagram represents a general architecture. Logic (saving, editing, removing etc.) is aggregated in the app. The database is just a shared storage.

![architecture diagram](https://github.com/oleghnidets/OHMySQL/blob/master/docs/architecture.png)