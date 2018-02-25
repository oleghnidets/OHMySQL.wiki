Have you ever wanted to have some _remote storage_ but you don't know time/knowledge for back-end? Do you know SQL?
If yes then you should continue reading.

Some time ago I tryied to implement my own app (client-server) but I did figure out that I couldn't write my own back-end. So I was trying to find a solution. And I came up to MySQL database. I understood that if I put my database on the server I can manage logic in my app. Yes, yes... I agree it is not shiny solution but that was a compromise. 

So following diagram represents general architecture. Logic (saving, editing, removing etc.) is aggregated in the app. Database is just a shared storage.
![architecture diagram](https://github.com/oleghnidets/OHMySQL/blob/master/docs/architecture.png)