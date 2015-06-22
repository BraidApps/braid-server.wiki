Welcome to the braid-server wiki!

To understand braid, a good place to start is to see what happens between a new user and a server.

Let's imagine that Joe has just installed a braid-compatible app on his phone.  He opens the app and it asks him to sign in or sign up.  He decides to register, chooses 'widgetcorp.com' as his domain, and fills in credentials and connects.

1. The app uses DNS to find the braid server responsible for Joe's selected domain and opens a secure websocket to that server.  Let's say, wss://braid.widgetcorp.com:25555.  

2. Once open, the app registers Joe with the server by sending a message:

```js
{
   id: 1, 
   type: 'request', 
   request: 'register', 
   data: {user: 'joe', password: 'aGVsbG8gd29ybGQ='}
}
```

3. The server responds:

```js
{
   id: 1, 
   from: {domain: 'widgetcorp.com'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   type: 'reply', 
   request: 'register', 
}
```

At this point, Joe has created a new braid account on the widgetcorp.com braid domain and his connection is authenticated.  Pretty simple!

4. Joe sends a quick message to Carol, a person he knows at Acme:

```js
{
   type: 'cast', 
   to: [{userId: 'carol', domain: 'acme.com'}], 
   request: 'im', 
   data: {message: 'hey, carol'}
}
```

5. Carol responds:

```js
{
   type: 'cast', 
   from: {userId: 'carol', domain: 'acme.com', resource: '9fc5256b-26a2-456e-9e48-1d49f2c6c378'}, 
   to: [{userId: 'joe', domain: 'widgetcorp.com', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   request: 'im', 
   data: {message: 'Hi, joe.  Glad you are using braid now!'}
}
```

Okay.  No big surprises here.  But let's review what we've seen...

First, notice that all of these messages are encoded using JSON and follow a similar structure.  Every message has a 'type' and a 'request'.  The types are 'request', 'cast', 'reply', and 'error.  The 'request' type is when the nature of the request requires a specific response, which will result in either a 'reply' or 'error' message in return.  The 'cast' type is when the message does not require a specific kind of response.  The request type in the message explains what the sender is trying to do, with more specific information always carried in the 'data'.

Messages are addressed using 'to' and 'from'.  The 'to' field, if present, is an array -- suggesting that you can address a message to multiple recipients if you want.  A braid client never needs to include a 'from' field, since the server always knows who the message is from and will populate the from field on the senders behalf automatically as it passes through.  

The address fields, you'll see, are structures containing some or all of userId, domain, and resource.  The userId and domain are what you would expect.  The 'resource' is a unique identifier for each session that a user establishes to a server.  So in the example above, Joe received a message from Carol from a specific resource.  Carol may have braid sessions open on multiple devices concurrently.  Joe's first message went to Carol without a specific resource, so braid delivered it to all of Carol's active sessions.  But after Carol's response, Joe can direct subsequent messages specifically to the session she is actively using.

The 'data' field in these examples just shows some simple text messages.  But this is a trivial example.  The data field can contain arbitrarily complex objects expressed in JSON.  The recipient knows what to expect there because the request type field establishes a "contract" about what should be in the data.

Here's one last thing to notice.  Carol's domain is not the same as Joe's.  When he sent his message, his braid server had to transfer the message over to Carol's braid server before it was delivered to her.  Braid servers know how to federate.  As long as two braid servers can reach each other over the network (public or private), then users on these different domains can work together. 

If you think about it, this last point is the most important of all.  It means that each group can set up their own braid server and still interoperate with anyone else in the world.  There's no central point of control.  No big company ever needs to see information exchanged over braid.  Compare that with any of the major internet services today.  

If you're paying attention, by this point you've probably figured out that braid has a lot in common with chat protocols.  That's true.  But this is just the starting point for braid.  When you learn about the rest of it, you'll see the real reason we're excited about it.