As you've seen, braid messages all have a 'request' field.  This field tells a message recipient what the sender wants, how the recipient should interpret the 'data' field, and what, if anything, they should respond with.  

Braid defines a number of basic request types that support the basic infrastructure.  Then applications are free to invent any other request type they want.  We'll talk about that later on this page.  Before getting to the various request types, it's important to understand the different message types.

# Message Types

There are four different valid values that can appear in the 'type' field of a braid message.  

### cast

This is used to deliver a message to someone when there is no specific immediate response required.  For example, a presence message is cast because it provides a notification but requires no response.

### request

This is a message that demands a response from the recipient.  For example, an 'auth' request requires the server to return a response to tell the client when the session has been authenticated, or why the authentication failed.  Every request message must include an 'id' field (a number) so that the sender can associate the response message (reply or error) to that request.  Typically a timer runs to ensure that a response comes within a certain time limit.

Note that it is legal to have multiple 'to' recipients in a request message.  Each recipient is expected to respond.  So the originator may get multiple replies.  And because a request sent to a "bare address" (i.e., an address that identifies a userId and domain, but not a resource) may be delivered to multiple active resources, this is another form of implicit multicast for which the originator may receive multiple replies.

### reply

A reply message is sent in response to a request message when the recipient has accepted and performed the request.  Depending the nature of the request type, the reply may or may not contain 'data' of a specific type.  The reply message must contain the same 'id' value as was in the corresponding request message and must be sent 'to' the full address appearing in the 'from' field.   Note that the 'id' field is only unique in the context of the original sender's session, so the recipient cannot draw any inference from that value.

### error

If a braid entity receives a request or cast message that it cannot process for some reason, it must return an error message to the sender.  In the case of a cast message, it should only return an error message if the cast message contained an 'id' field, which is not mandatory.  The error message should contain the same request type and code and message fields.  The code is a number corresponding to the standard HTTP error codes and the message is a human-readable message providing further clarity on the cause of the error.  In the specific case of a request type that is unknown to the recipient, they should return a 406 code with message, "Unknown request type".  For all other types of errors, an appropriate code should be selected.   400-series codes for normal errors and 500-series codes for internal errors.

For example,
```
{
   id: 242, 
   from: {userId: 'karen', domain: 'widgetcorp.org', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   type: 'request', 
   request: 'http://example.org/braid/start-tracking' 
}

{
   id: 242, 
   to: {userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}, 
   from: [{userId: 'karen', domain: 'widgetcorp.org', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'}], 
   type: 'error', 
   request: 'http://example.org/braid/start-tracking',
   code: 401,
   message: 'You are not authorized to start tracking'
}
```

# Authentication

### auth

```js
{
   id: 1, 
   type: 'request', 
   request: 'auth', 
   data: {user: 'joe', password: 'aGVsbG8gd29ybGQ='}
}

{
   id: 1, 
   from: {domain: 'widgetcorp.com'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   type: 'reply', 
   request: 'register' 
}
```

The auth request is used by a client to ask a server to authenticate its session.  Until the session is authenticated, the server will not provide any services to this session.  The request carries user credentials.  The credentials include userId and password.  The password is base64-encoded as a modest additional security feature for "over-the-shoulder" viewing (e.g., in case a client log entry displays this message contents).  But remember that the message is encrypted in transit so remains secure.

If the credentials are accepted, the server responds with a 'reply' that is addressed 'to' the user and includes a unique one-time resource string that uniquely identifies the session.  If the authentication is unsuccessful, the server may choose to close the connection or allow a limited number of additional attempts.  When there is an error, the server returns an 'error' message with an appropriate code and message, such as 401 Not Authorized.

### register

```js
{
   id: 1, 
   type: 'request', 
   request: 'register', 
   data: {user: 'karen', password: 'aGVsbG8gd29ybGQ='}
}

{
   id: 1, 
   from: {domain: 'widgetcorp.com'}, 
   to: [{userId: 'karen', domain: 'example.org', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'}], 
   type: 'reply', 
   request: 'register' 
}
```

For a user who doesn't yet have a braid account on the targeted domain, the client can send a 'register' message.  This looks like an 'auth' request, except that it also asks the server to create the account.  If successful, the client receives a 'reply' message similar to the 'auth' reply.  Otherwise, an error is returned.

# Presence

Unlike email, braid is designed for real-time communication.  That means that users need to know which of their contacts are online and, if so, how to reach them.  And we must expect that users may be connected via multiple devices and apps at the same time.

Braid follows a model for this similar to XMPP, the standardized chat protocol, although braid's version of this is somewhat simpler.  Once you know the userId and domain of a braid user -- on your domain or any other, you can send a 'subscribe' message to them.  This offers to them information, now and later, about your "presence" -- i.e., notifications about when you open and close sessions.  They may or may not choose to reciprocate by sending you a "subscribe" message in return.  Braid does not require any symmetry in these subscriptions.  If someone sent you a 'subscribe', you'll start getting notifications about their presence even if they won't be receiving any notifications about yours.

```js
{
   to: [{userId: 'karen', domain: 'example.org'}], 
   type: 'cast', 
   request: 'subscribe'
}
```

A presence notification comes from the domain in which a session has opened or closed.  The presence notification identifies the userId and domain of the user, the resource associated with the session, and an indication of whether it has opened or closed.

```js
{
   from: {domain: 'widgetcorp.com'}, 
   type: 'cast', 
   request: 'presence', 
   data: {
      target: {userId: 'karen', domain: 'widgetcorp.com', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'},
      online: false
   }
}
```

When you come online, you want to find out about the current presence of your contacts.  To support this, you can send a 'roster' message to your domain.  It is tracking presence for all of your subscriptions (including that of others on different domains as well) and will respond with a complete list of your targets and their currently active resources.  Notice how the response will come from your domain, even though it includes information about targets in other domains.

```js
{
   id: 31, 
   type: 'request', 
   request: 'roster'
}

{
   id: 31, 
   from: {domain: 'widgetcorp.com'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   type: 'reply', 
   request: 'roster',
   data: {
      targets: [
          {
             userId: 'karen', 
             domain: 'widgetcorp.com', 
             resources: ['273516ed-65cb-43ce-b2d5-65a88b8168dd', 'dee6568e-fd41-49a3-9b85-bc7e16093f1d']
          },
          {
             userId: 'bob', 
             domain: 'acme.com', 
             resources: ['5cdd6ef7-6dcd-4949-bf6a-1f4f03640173']
          }
      ]
   } 
}
```

As you can send a 'subscribe' message, you can also send an 'unsubscribe' message at any time to a given subscriber.  This will remove that subscription and the message will notify them accordingly.  Again, they can choose to unsubscribe in return or not.

```js
{
   to: [{userId: 'karen', domain: 'example.org'}], 
   type: 'cast', 
   request: 'unsubscribe'
}
```

It is permissible to send multiple subscribe messages to the same target, as a way of encouraging a reciprocal subscription.  But these subsequent messages will not affect the behavior of your domain regarding your subscription.

# Communication

Braid is all about collaboration.  Many people associate collaboration with messaging.  And, indeed, we see messaging as being an essential part of braid.  But we foresee a wide variety of ways to exchange communication between people.  The most interesting parts of braid use a variety of specialized request types.  

However, it would seem silly not to have a way to simply send a textual message between clients.  So we do have an request type for that. 

### im

This request type is for sending a simple text message to one or more recipients.  We do not anticipate that this will be commonly used for real communication for a variety of reasons.  But it provides a simple mechanism that is always available.

```
{
   id: 251, 
   from: {userId: 'karen', domain: 'widgetcorp.org', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   type: 'cast', 
   request: 'im',
   data: {message: 'Hi, Joe.  How are things with you?'} 
}
```

# Utility messages

### hello

```js
{
   id: 2, 
   type: 'request', 
   request: 'hello', 
   data: {
      product: 'sample braid client',
      version: '0.3.1',
      capabilities: {}
   }
}

{
   id: 2, 
   from: {domain: 'example.org'},
   type: 'reply', 
   request: 'hello', 
   data: {
      product: 'braid-server',
      version: '0.2.4',
      capabilities: {
          auth: {v: 1},
          presence: {v: 1},
          federation: {v: 1}
      }
   }
}
```

This allows the sender to provide information to the recipient about itself, and to solicit information in return.  This information describes the app and context as well as a set of "capabilities" which help to make braid extensible.  Unlike other protocols, capabilities are described as objects, so they can be as descriptive as needed (rather than being a simple array of strings).

Note that 'hello' is not a negotiation as you see in some protocols.  It is simply declarative.  Both sides are describing themselves and their capabilities.  It is up to the other side to decide what, if anything, to do with that information.  

Hello messages can go between a client and server, in which case no addressing is required.  But these messages can also be exchanged between any two addressable braid entities.  However, they will only be delivered past the client's own server if the client's session has first been authenticated.

Braid entities can choose not to respond to a hello request with the requested information, but must then respond with an error message with the appropriate error message and code, such as 401, Not Authorized.

### ping

A ping request is typically used for testing.  The recipient is expected to reply immediately.  Neither the request nor reply carries any data.  

```js
{
   id: 3, 
   type: 'request', 
   request: 'ping'
}

{
   id: 3, 
   from: {domain: 'example.org'},
   type: 'reply', 
   request: 'ping'
}
```

Note that pings can go from a client to its server, or between any two addressable entities in braid.  So your client can ping another client if you know its address.

# Federation

Server-to-server messages are the same as those described above.  However, there are some additional request types that are particular to federation.

### federate

When one braid server wants to federate with another domain -- i.e., open a connection so that messages can be delivered between the domains -- then it opens a connection to that domain and then sends a 'federate' message like this:

```js
{
   id: 1,
   from: {domain: 'example.org'},
   to: [{domain: 'widgetcorp.com'}], 
   type: 'request', 
   request: 'federate',
   data:  {token: '24a96e87-8db0-40fb-ae0c-188687341104'}
}

{
   id: 1,
   from: {domain: 'widgetcorp.com'},
   to: [{domain: 'example.org'}], 
   type: 'reply', 
   request: 'federate'
}
```

### callback

After replying, the receiving domain closes this socket and initiates a callback to the calling domain.  It opens a socket to the server responsible for the originating domain and sends a callback request:

```js
{
   id: 1,
   from: {domain: 'widgetcorp.com'},
   to: [{domain: 'example.org'}], 
   type: 'request', 
   request: 'callback',
   data:  {token: '24a96e87-8db0-40fb-ae0c-188687341104'}
}

{
   id: 1,
   from: {domain: 'example.org'},
   to: [{domain: 'widgetcorp.com'}], 
   type: 'reply', 
   request: 'callback'
}
```

At this point, this federation connection has been authenticated and messages can be exchanged in both directions between these domains.

### close

The federation connection can be used by either domain for on-going messages to be delivered between the domains.  But if the connection has been idle for an extended period, either server is free to close the connection.  But to avoid race conditions (such as a message that was about to be sent just as the far end was concluding that it was idle), the server which wants to close the connection should first issue a close request and delay closing the connection until after receiving a response (or timing out):

```js
{
   id: 12341,
   from: {domain: 'widgetcorp.com'},
   to: [{domain: 'example.org'}], 
   type: 'request', 
   request: 'close'
}

{
   id: 12341,
   from: {domain: 'example.org'},
   to: [{domain: 'widgetcorp.com'}], 
   type: 'reply', 
   request: 'close'
}
```

# Tiles

The subject of tiles is an important part of braid and is discussed in its own section.

# Custom Request Types

Anyone can define new request types for end-to-end messages.  To avoid naming collisions, all custom request types must be expressed in the form of a URL using a domain under the control of the inventor.  For example, if you control the example.org domain, you could invent a request type called 'http://example.org/braid/fetch-song' and describe the structure of the object, if any, that should appear in the data field, as well as if there should be a reply and, if so, what the structure of the data should be in that reply.

What happens if the app you are talking to doesn't understand the request you send them?  This is handled by requiring that the recipient always respond to a 'request' or 'cast' message directed to them with a request type they don't understand with an 'error' response such as:

```js
{
   id: 241, 
   from: {userId: 'philip', domain: 'widgetcorp.com', resource: '94e5aaa7-6f57-447e-8445-1a452e6eda2f'}, 
   to: [{userId: 'joe', domain: 'example.org', resource: '58fa79d5-e970-4fdd-a049-872e1594ed5b'}], 
   request: 'http://example.org/braid/fetch-song' 
   type: 'error',
   code: 406,
   message: 'This request type is not supported' 
}
```