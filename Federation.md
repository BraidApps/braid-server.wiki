One of the most important aspects of braid is that it is open and federated.  No big company controls it.  You never have to share your data or communications with anyone else.  Set up your own braid server and you control everything.  You can use braid to talk to anyone else on the planet who has a braid server.

Braid is not unique when it comes to federation.  Email, for example, is a federated protocol.  While there are many things that are wrong with email, isn't it great that you can choose any email client you want, any email service, and can still exchange email with anyone on the planet!

We want the best that federation provides, but we also want to avoid the pitfalls we've seen in the past.  The braid approach is simple and, we think, very effective.

Braid servers do not have to be on a public network.  You can set up one or more braid domains inside your firewall, for example, and never interconnect them to the public network.  But it's also worth recognizing that even if you do choose to connect your braid server to the public network, any communications you have with your colleagues within your domain never leaves your firewall.  So you should be able to have the best of both worlds.

Federation between braid domains happens when a message is sent that has a recipient address that is in a different domain.  The braid server involved is responsible for finding the appropriate server that handles that domain and delivering a copy of the message to that server.  That server will take care of delivering it to the intended recipient(s) in that domain.  

Just as braid clients connect to their server using a secure websocket, so too do braid servers connect to each other via secure websockets.  On these server-to-server connections, authentication works differently, but the message exchanges work exactly the same way.

## Domain Name Resolution

To find the hostname and port number for where to connect to reach a given braid domain, a braid server first uses DNS and gets the appropriate service (SRV) records.  The service required is _braid-server._tcp.<domain> where <domain> is the domain to be contacted.  The relevant SRV record for example.org might look like, for example,

```
_braid-server._tcp.example.org. 86400 IN SRV 0 5 4088 braid1.example.org.
``` 

As a result, the server will open a websocket to `wss://braid1.example.org:4088` to get to the example.org domain.

If there are no matching SRV records then the server can fallback to another mechanism for finding the appropriate server to contact by using the domain name and a standard port number, 25557.  Therefore, it would next try, `wss://example.org:25557`.

If neither of these connections work, then the domain is considered unreachable.

Note that braid does not allow any insecure connections.  So attempts to connect to `ws://` should be ignored.

## Callbacks

As described elsewhere, it is essential that braid servers can guarantee that the server they are talking to has authority for the domain that they claim to represent.  When one server wants to open a connection to another one, presumably because it has messages to deliver to that domain, then it must establish two-way trust.  It does this by opening a connection just long enough to send a 'federate' message carrying a one-time token.  This effectively asks the recipient domain to open a connection in the reverse direction and authenticate using a 'callback' message.  Then both sides know they are talking to the correct server and messages on the final socket in both directions are secure.

## Idle

Server-to-server federation may be temporary.  Two users on different domains may be exchanging messages at one time and not another.  Typically server-to-server connections remain open as long as there continue to be messages exchanged -- for minutes, hours, days, or even weeks.  But either server is free to close the connection at any time.  Before doing so, it sends a 'close' message and waits for a response before closing the socket.  In this way, race conditions are avoided which could result in lost messages.  

## Multi-hop routing

Braid servers are never allowed to transit messages.  They can send message from clients in their domain to other domains.  And they can deliver messages received from other domains to clients in their domain.  But they may never deliver a message received from a different domain on to yet another domain.  If this were allowed, braid would get much more complicated, trying to avoid routing loops and security violations.

## Federated Presence

When you open or close a session, all of your subscribers are notified about that, so that they'll know about your presence change, including the new or deleted resource.  But does this work across domains?  Yes.

When you send a 'subscribe' message to a user in a different domain, it is delivered like any other cross-domain message -- going from your server to the server for that domain and then on to the recipient.  Along the way, each server takes action.  Your server records this new foreign recipient as a subscriber of yours.  Likewise, the server for the foreign domain does the same thing.

Now when you open a new session, your server looks up all of your subscribers.  For each of them that is in your own domain, the server sends each a presence notification.  For subscribers in other domains, the server makes a list of distinct domains and sends each a presence notification -- directed at the domain, rather than at any one recipient in that domain.  It is counting on each of these other servers to know about your subscribers in their domain.  They will update their own roster entries (to be able to respond property to 'roster' requests from their users) and will send the presence message to each of your subscribers that are currently active.

