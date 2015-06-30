An essential component of collaboration is file sharing.  Braid includes a mechanism for federated file sharing -- meaning that people in different braid domains can share files through braid, without requiring that they both establish identities on the same service.

File sharing is used in other parts of braid -- most notably for tiles, where part of the shared state of a tile is a set of files.  The tile state itself refers to the files indirectly -- as references to the shared files described here.

## What is federated file sharing?

Suppose that I put a file onto a server and give you permission to access that file.  This is an obvious way to accomplish file sharing between two or more people.  The problem with this is that to remain secure, I need to be confident that the server can authenticate the identity of anyone who claims to be entitled to access a file.  In a federated system that doesn't work because my file server doesn't know how to authenticate your identity if you are in a different domain.

Federated file sharing solves this problem in a different way.  If I want to share a file with you, I encrypt the file and make that encrypted file available to anyone who asks for it.  Then I share the encryption key with those people that I want to share the file with.  Anyone can get the file, but it is useless to all except those who have the key to decrypt it.

## How does file sharing work within braid?

Braid works based on domains.  Each user has an identity in a domain.  A braid client connects to the braid service (normally using DNS SRV records to find the appropriate server to connect to), opens a websocket, and exchanges messages.  For file sharing, braid has a second service, called braid-file-service.  The server responsible for file sharing for your domain is found using another DNS SRV lookup for this service name.  To share a file, you start by using HTTPS to upload (PUT) your file to that server.  The server responds with a JSON-encoded response that includes information about this file.

The file that you upload is normally encrypted using a key of your choice.  Optionally, for client convenience, you can ask the braid file server to do the encryption for you in which case the encryption key is also returned to you.  In either case, the braid file server stores the file in its encrypted form and is then able to provide it to anyone that knows the unique ID that was assigned to that file by the server.

To share the file, you simply deliver a file descriptor to someone else.  The file descriptor includes the domain where the file was stored, the unique ID of that file, and the key used to encrypt it.  When they want that file, they can find the responsible server and issue an HTTPS GET request encoding the domain and file ID into the URL.  The server will return the encrypted contents of the file.

As a convenience, the server is also able to decrypt the file on the fly if the URL includes a query parameter with the encryption key.  Note that when storing the file, the server does not keep the encryption key, so when asked to retrieve the file, the server does not try to compare the encryption key, but simply uses the key provided to decrypt the contents.

Braid file servers are also able to federate.  That means that instead of a client asking a braid file server for a foreign domain to get a file, the client is also able to ask the braid file server responsible for their own domain for a file using a descriptor that refers to a foreign domain.  In that case, the file server will ask the foreign domain's file server if needed.  But having fetched it once, the file server may choose to store or cache the file so that subsequent requests can be serviced more efficiently.  

## Why ask the server to do the encryption/decryption?

You'll have noticed that the originating client can do the file encryption itself, or ask the server to do it on its behalf.  Likewise, the receiving client can do the decryption itself, or ask the server to decrypt.  Why have both mechanisms?

In particular, the server-side decryption is particularly convenient for the following reason.  If the server is holding an encrypted file that contains a photo, for example, then a client that wants to display that photo on a webpage would have to fetch the file, decrypt it, then generate an appropriate local URL (such as a data: URL) to display the data.  With server-side decryption, the client can simply set the src attribute of the img tag to a URL on the file server that requests on-the-fly decryption.  Remember that the braid-file-server always operates on HTTPS, so the contents remain encrypted over the wire.  But they remain unavailable to any client that does not have the correct encryption key to offer the server.

## Examples

Suppose that joe in the example.org domain wants to share a photo with bob in the widgetcorp.com domain.  Here's how that will work.

Joe's client uses DNS to find an SRV record for the 'example.org' domain whose service is 'braid-file-service'.  Let's suppose that server is files.example.org:25567.  Next Joe's client issues an HTTPS request to PUT the photo file, and requests server-side encryption:

```
PUT https://files.example.org:25567?encrypt=true
Content-Type: image/png
Content-Length: 493595
Authorization: Basic am9lQGV4YW1wbGUub3JnOnBhc3N3b3Jk==
(unencrypted file contents here)


Response:
Status-Code: 200
Content-Type: application/json

{
   domain:  'example.org',
   fileId:  'b88b1ad9-6b2b-4f7d-8601-fd784ba47f81',
   key: 'a7bd65ed-1f40-4096-9b1a-57ce8ddf6993'
}
```

Notice that the PUT request uses Basic Authentication (username and password) so that the braid file server knows who is uploading the file.  This allows the braid server, for example, to regulate how much storage is being used by each user.

The server has assigned a unique ID to the file, created a random encryption key, encrypted it and stored it.  It then returned the JSON-encoded descriptor in the response.

Next, Joe sends the file descriptor to Bob.  This can be done using any secure means they choose.  But one common way to do this is as part of a 'file-add' tile mutation.

Now Bob wants to display Joe's photo on a web page on his client.  Following the federation model, the URL that Bob uses is on the file server in Bob's domain.  Using DNS, Bob found his own file server at fileserver.widgetcorp.com:30001.

```
GET https://fileserver.widgetcorp.com:30001/example.org/b88b1ad9-6b2b-4f7d-8601-fd784ba47f81/beach.png?decrypt=true&key=a7bd65ed-1f40-4096-9b1a-57ce8ddf6993
```

Note that the URL contains the originating domain and the file ID.  It also has parameters that request that Bob's server do on-the-fly decryption.

Also, notice that Bob's client has put a filename ('beach.png') on the end of the URL after the domain and file ID.  This is ignored by the server, but serves an important purpose, because it assigns the default filename for Bob's own browser so that if the user chooses to save that file locally, that will be the name it will choose.

Bob's server checks to see if it already has cached this file.  If it hasn't, then it will issue a request to Joe's file server to get a copy of the file.  (It uses DNS to find the server appropriate to the example.org domain.)

```
GET https://files.example.org:25567/example.org/b88b1ad9-6b2b-4f7d-8601-fd784ba47f81
```

Notice that Bob's file server does not request decryption from Joe's server.  It gets the file in its encrypted form and if it caches it, it will also cache it in this form for security reasons.  Using the data it receives, it now decrypts the file (because of the parameters on the request it is serving) and returns it to Bob.