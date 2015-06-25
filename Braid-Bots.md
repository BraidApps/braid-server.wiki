In distributed apps, we can deal with offline scenarios as long as when a user comes back online they synchronize their state with others.  But what happens when two users are never online at the same time?  Suppose Rajiv works in India and Joe works in Boston.  They are never at work at the same time.  How will they ever get synchronized?

One solution is for Rajiv and/or Joe to leave their apps online even when they are not working.  But that is not always practical.  Another option is to depend on someone else who is online all the time.  The braid protocol will share tiles between all members.  So even if Joe made a change to a tile, Rajiv can get that change later by asking for it from anyone who has that tile and is online.

This is the genesis of 'bots'.  These are braid entities that act like extra devices for braid users but that are online all of the time.  The main purpose of these entities is to provide an online presence for state synchronization, even when the actual user they represent is not online.  Bots can conceptually exist anywhere.  But this implementation of braid-server builds bots into the server itself.  Every user that has an account on this server automatically has a bot that will be online all of the time on their behalf.

Remember that when you open a new braid session, the server assigns you a unique 'resource' that becomes part of your address to uniquely identify that session.  So, for example, Joe's full address is

```js
{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'} 
```

Joe could be online on two different devices at the same time, and each would have a different resource.  When Joe creates a new tile, the client will typically send a tile-share to ```{userId: 'joe', domain: 'example.org'}``` so that all other endpoints authenticated with Joe's identity will get a copy of the tile and will stay in sync with it.

Braid bots automatically appear for every user.  In this server implementation, the bots will always have a special resource, ```!bot```.  This resource works like every other one.  It has a special format just to help identify it as an automated endpoint rather than one representing an actual user.  

The braid bot represents the user as you would expect.  If sent various requests, like 'ping', 'tile-inventory', 'tile-mutation', etc., it will act like any other client.  However, bots are conservative.  They will not make any questionable choices.  For example, if Joe's bot receives a tile-share message from another of Joe's endpoints, then the bot will send back a tile-accept so that it keeps a copy of all of Joe's tiles.  But if Joe's bot receives a tile-share from Bob, it will not send a tile-accept because the bot doesn't know whether Joe actually wants that tile or not.  The bot always enforces tight security so that it will never share any information when it shouldn't.