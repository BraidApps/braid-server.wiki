It's vital that braid is totally secure.

Braid is a federated system.  We've learned a lot from email -- the world's most widespread federated protocol today.  Unlike email, braid is completely new, so we can avoid a lot of old pitfalls.

- Unlike the old days, we can afford to require that every link between braid entities is SSL-encrypted.  

- All clients must authenticate before any message they send will be processed.

- Braid servers don't trust each other.  When one server needs to deliver messages to another domain, it opens a connection to the server responsible for that domain and requires it to "call back" using an authentication token it provides, ensuring that once that callback connection is established both ends are guaranteed that they know the identity of the domain they are talking to.

- Multi-hop routing is not permitted in braid.  When a braid client asks its server to deliver a message to a user in a different domain, it is not allowed to transit any other intermediate domain.  This ensures that no one else ever gets to look at the message along the way.

- The data portion of a message is never relevant to intermediaries in the braid delivery process.  For that reason, endpoints are free to use end-to-end encryption of the data portion if they choose, using keys only available to the endpoints, regardless of the delivery process.

# Client Authentication

To authenticate a braid session, after opening a websocket, the client sends a request like this one:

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
   to: [{userId: 'joe', domain: 'widgetcorp.org', resource: 'db9206a0-6141-45ac-93c5-465ee7bd78ca'}], 
   type: 'reply', 
   request: 'auth' 
}
```

Note that there is no addressing in this message.  Until authenticated, the only entity the client can communicate with is its server and therefore the recipient is implicit.  For an 'auth' request, the data must contain a set of user/password credentials.  Depending on the server configuration, these credentials could be authenticated in a variety of ways, including typical username/password in a database (using a hash) or via LDAP, for example, to a corporate server.  Eventually, braid may support other authentication techniques as well, including multi-factor.

If enabled, some braid servers may support in-band registration, so that the user can create a new account on the fly by using a 'register' request instead of 'auth'.  If a positive reply is returned, then the account has been created and the session is the considered authenticated.

```js
{
   id: 1, 
   type: 'request', 
   request: 'register', 
   data: {user: 'bob', password: 'cGFzc3dvcmQ='}
}

{
   id: 1, 
   from: {domain: 'widgetcorp.com'}, 
   to: [{userId: 'bob', domain: 'widgetcorp.org', resource: '273516ed-65cb-43ce-b2d5-65a88b8168dd'}], 
   type: 'reply', 
   request: 'register' 
}
```

Note that braid is built on top of secure websockets.  This keeps authentication very simple and secure -- because unlike REST requests that need to deal with tokens and signing, once an authentication has occurred on a websocket, the socket is secured for the lifetime of that socket and so no other metadata has to be continually exchanged.  If the socket is closed, then one authenticates again on the new socket.

# Server-to-Server Authentication

The main problem with a federated protocol is dealing with malicious servers that pretend to represent a domain that they don't represent.  In braid this is solved in a simple way.  When a server has messages to deliver to a different domain, it opens a connection to the server responsible for that domain (based on looking for DNS SRV records).  It knows, therefore, that whoever responds is, indeed, responsible for that domain.  But the receiving server doesn't know for sure that the caller actually has authority for the domain that they claim to be representing.  So the caller passes a security token to the recipient domain and, effectively, say, "call me back".  

```js
{
   from: {domain: 'widgetcorp.com'},
   to: [{domain: 'acme.com'}],
   type: 'request', 
   request: 'federate', 
   data: {token: 'd21ef644-1663-4702-abf1-cb5281b93832'}
}

{
   from: {domain: 'acme.com'},
   to: [{domain: 'widgetcorp.com'}],
   type: 'reply', 
   request: 'federate'
}
```

The receiving server closes the original connection and opens a new websocket to the requester's domain (again based on DNS SRV records).  Once opened, it sends a 'callback' message containing that same token.

```js
{
   id: 1, 
   from: {domain: 'acme.com'},
   to: [{domain: 'widgetcorp.com'}],
   type: 'request', 
   request: 'callback', 
   data: {token: 'd21ef644-1663-4702-abf1-cb5281b93832'}
}

{
   id: 1, 
   from: {domain: 'widgetcorp.com'},
   to: [{domain: 'acme.com'}],
   type: 'reply', 
   request: 'callback'
}
```

Both side now are guaranteed to be talking to a server that is responsible for the domain they represent.

We are also studying the possible benefits of potentially requiring certificate exchanges between braid servers.