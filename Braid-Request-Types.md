As you've seen, braid messages all have a 'request' field.  This field tells a message recipient what the sender wants, how the recipient should interpret the 'data' field, and what, if anything, they should respond with.  

Braid defines a number of basic request types that support the basic infrastructure.  Then applications are free to invent any other request type they want.  We'll talk about that later on this page.  

# Authentication

### auth

The auth request is used by a client to ask a server to authenticate its session.  Until the session is authenticated, the server will not provide any services to this session.  The request carries user credentials.  If the credentials are accepted, the server responds with a 'reply' that is addressed 'to' the user and includes a unique one-time resource string that uniquely identifies the session.  If the authentication is unsuccessful, the server may choose to close the connection or allow a limited number of additional attempts.  When there is an error, the server returns an 'error' message with an appropriate code and message, such as 401 Not Authorized.

### register

For a user who doesn't yet have a braid account on the targeted domain, the client can send a 'register' message.  This looks like an 'auth' request, except that it also asks the server to create the account.  If successful, the client receives a 'reply' message similar to the 'auth' reply.  Otherwise, an error is returned.

# Presence

Unlike email, braid is designed for real-time communication.  That means that users need to know which of their contacts are online and, if so, how to reach them.  And we must expect that users may be connected via multiple devices and apps at the same time.

Braid follows a model for this similar to XMPP, the standardized chat protocol, although braid's version of this is somewhat simpler.  Once you know the userId and domain of a braid user -- on your domain or any other, you can send a 'subscribe' message to them.  This offers to them information, now and later, about your "presence" -- i.e., notifications about when you open and close sessions.  They may or may not choose to reciprocate by sending you a "subscribe" message in return.  Braid does not require any symmetry in these subscriptions.  If someone sent you a 'subscribe', you'll start getting notifications about their presence even if they won't be receiving any notifications about yours.

A presence notification comes from the domain in which your session has opened or closed.  The presence notification identifies the userId and domain of the user, the resource associated with the session, and an indication of whether it has opened or closed.

When you come online, you want to find out about the current presence of your contacts.  To support this, you can send a 'roster' message to your domain.  It is tracking presence for all of your subscriptions (including that of others on different domains as well) and will respond with a complete list of your targets and their currently active resources.

As you can send a 'subscribe' message, you can also send an 'unsubscribe' message at any time to a given subscriber.  This will remove that subscription and the message will notify them accordingly.  Again, they can choose to unsubscribe in return or not.

It is permissible to send multiple subscribe messages to the same target, as a way of encouraging a reciprocal subscription.  But these subsequent messages will not affect the behavior of your domain regarding your subscription.

# Communication

Braid is all about collaboration.  Many people associate collaboration with messaging.  And, indeed, we see messaging as being an essential part of braid.  But we foresee a wide variety of ways to exchange communication between people.  The most interesting parts of braid use a variety of specialized request types.  

However, it would seem silly not to have a way to simply send a textual message between clients.  So we do have an request type for that. 

### im

This request type is for sending a simple text message to one or more recipients.  We do not anticipate that this will be commonly used for real communication for a variety of reasons.  But it provides a simple mechanism that is always available.

# Utility messages

### hello

This allows the sender to provide information to the recipient about itself, and to solicit information in return.  This information describes the app and context as well as a set of "capabilities" which help to make braid extensible.  Unlike other protocols, capabilities are described as objects, so they can be as descriptive as needed (rather than being a simple array of strings).

Note that 'hello' is not a negotiation as you see in some protocols.  It is simply declarative.  Both sides are describing themselves and their capabilities.  It is up to the other side to decide what, if anything, to do with that information.  

Hello messages can go between a client and server, in which case no addressing is required.  But these messages can also be exchanged between any two addressable braid entities.  However, they will only be delivered past the client's own server if the client's session has first been authenticated.

Braid entities can choose not to respond to a hello request with the requested information, but must then respond with an error message with the appropriate error message and code, such as 401, Not Authorized.

### ping

A ping request is typically used for testing.  The recipient is expected to reply immediately.  Neither the request nor reply carries any data.  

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
