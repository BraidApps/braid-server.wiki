Welcome to the braid-server wiki!

To understand braid, a good place to start is to see what happens between a new user and a server.

Let's imagine that Joe has just installed a braid-compatible app on his phone.  He opens the app and it asks him to sign in or sign up.  He decides to register, chooses 'widgetcorp.com' as his domain, and fills in credentials and connects.

- The app uses DNS to find the braid server responsible for Joe's selected domain and opens a secure websocket to that server.  Let's say, wss://braid.widgetcorp.com:25555.  

- Once open, the app registers Joe with the server by sending a message:

```js
{
   id: 1, 
   type: 'request', 
   request: 'register', 
   data: {user: 'joe', password: 'aGVsbG8gd29ybGQ='}
}
```

- The server responds:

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

- Joe sends a quick message to Carol, a person he knows at Acme:

```js
{
   type: 'cast', 
   to: [{userId: 'carol', domain: 'acme.com'}], 
   request: 'im', 
   data: {message: 'hey, carol'}
}
```

- Carol responds:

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

First, notice that all of these messages are encoded using JSON and follow a similar structure.  This makes things simple and extensible.  You 'cast' a message if the request type doesn't require a specific response.  You 'request' when you are asking for something specific in a 'reply', or an 'error' if the recipient can't handle your request.

Messages are addressed using 'to' and 'from'.  Braid supports multicast, so braid will deliver the same message to many recipients for you.

Braid addressing is structured:  userId, domain, and resource.  The resource allows for a single user to be connected on multiple devices and apps at the same time.  You can send a message to a specific user session, or omit the resource and it will be delivered to all active sessions for that user.

The 'data' field here is trivial.  But as a JSON object whose structure depends on the nature of the request type, braid can carry almost anything.  The request types you see here are simple ones, but even these are extensible, because you can use anything you want for request types as long as you formulate them as URLs to avoid naming collisions.  So, for example, 'http://example.org/braid/start-recording' is a valid request type that braid will deliver.  It is up to the apps exchanging this message to know what it means, and how to interpret the associated data object.

Here's one last thing to notice.  Carol's domain is not the same as Joe's.  When he sent his message, his braid server had to transfer the message over to Carol's braid server before it was delivered to her.  Braid servers know how to federate.  As long as two braid servers can reach each other over the network (public or private), then users on these different domains can work together. 

If you think about it, this last point is the most important of all -- especially when you realize that braid-servers are open-sourced and free for anyone to deploy.  It means that each group can set up their own braid server and still interoperate with anyone else in the world.  There's no central point of control.  No big company ever needs to see information exchanged over braid.  Compare that with any of the major internet services today.  

By this point you've probably figured out that braid has a lot in common with chat protocols.  That's true.  But this is just the starting point for braid.  It gets a lot more exciting when we start to talk about collaborative applications over braid.