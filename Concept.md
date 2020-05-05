## Proces
### First ideas 
So, first off I thought about Spotify immediately, because I love music, I was recently chanting that I wanted to try the Spotify API. But last year someone had a similar idea, and other people this year too. I think I'll save the API for a personal project. 
Secondly, I thought about watching movies together even though there's a distance. Yes it's a thing, I watch movies with someone far far away. That experience could be greatly enhanced. 
But it's a bit, idk, boring? And I'm a little afraid in terms of jurisdiction and for instance the Netflix APi. 

Anyway, I thought, why not make a realtime translation webapp. It would become a smaller world if you'd be able to talk to someone in Japan or Mexico. A whole world would open up. I know there are similar existing applications, but not a lot, and I could add other features as well. 
I figured the Google translate API is something I don't really want to touch because I don't want to give away any credit card credentials. But there are great alternatives I've seen so far. Like the Bing translation API. Gonna dive a little deeper and check if my concept will hold up with some tuning. 

### Week 1 : Setup
Started with getting my repo up and running and setting up my express server. 
Once this was ready, I claimed my Mongo Atlas student privileges and I followed a chat demo / tutorial. 
The tutorial was written in jQuery, so I wrote it in Vanilla JS. 
Made a message scheme with Mongoose. Added Socket.io and deployed on Heroku. There were some startup issues, like the whitelisting of IP addresses. Because Heroku has highly variable IP addresses. 
So I went to Stackoverflow but unfortunately they gave me an answer I was afraid of. The only and easy solution is to whitelist everything while not in production mode. So I went with that. 

## Concept V5
Had a rough time coming up with a good idea. I don't know why. Maybe it feels too restrictive to me, while it's not. And that's why I'm kinda in a loop of rejecting my own ideas because I see obstacles I feel I can't conquer.

~Anyway, I figured out that it's sometimes hard to plan when you can play a game together with friends. It's almost always roughly spontaneous moments I get to play together with a friend. And probably half of those moments are left unnoticed. Then there are friends or players from different timezones, sometimes they want to play, because they just had dinner in the evening and they just want to chill. But then in the Netherlands it's already midnight.~

~Could there be a way of presenting this information in a manner that we don't have to think about who's online, who's not, when do I have free time and am I able to play, when should you get out in the sun?~

~Why not make this more convenient?~

~* So I want to use the Steam API mainly to check who's online, get a friends list for instance, get games in common?~
~* Want to use the OpenWeather API for additional hints about wether you can game or when you should get out and enjoy the weather~
~* Maybe graph for additional realtime data from Steam~
~* Maybe Google Calendar for actually checking if your schedule is full or not?~

## Final concept

## Data lifecycle
### Server responsibility
### Database responsibility
### Caching?

### Features
**Artist**
* Host show
* Add show 
* Configure show
  - Configure ticket price
  - Configure room size?

### Data - what makes it realtime? 
### Video and audio stream with WebRTC
### Shows list live updates
### Chatting during show
### Ticket system?


