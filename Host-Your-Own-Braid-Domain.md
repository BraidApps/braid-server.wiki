Braid is a federated server.  Unlike most internet services, you can choose your preferred service provider, or even become your own service provider by hosting your own domain.  And while doing this, you aren't cut off from anyone else using Braid, because users on different domains can communicate together.

This braid server implementation is open-source.  With it and a bit more, you can host your own braid domain.  Here's how:

### Step 1:  Choose a domain

First, you'll need a domain that you can use.  If you have an existing domain, you can use it.  Or you can use a subdomain of an existing domain.  Or you can purchase a new domain through any of the domain providers.  For explanation purposes, let's suppose that you are going to use the domain 'example.org'.

Next, you'll need a server on which you can run the braid server.  If you want your braid server to federate with other braid servers, it will need to have a public IP address.  One option is to host your braid server on a virtual machine at Amazon, RackSpace or another IaaS provider.  Note that this server does not have to be the same server that is providing other services for the same domain.  For example, you are free to have the web and/or email server for your domain hosted on a different server.  You'll see how in a moment.  So let's assume that you're going to host your braid domain on a server at braid.example.org.

Your server can run any operating system that supports node.js which includes MacOS, Windows, Linux, or even ChromeOS. 

### Step 2:  Install node.js

Once you have your server up and running, [install node.js](https://nodejs.org/download/).  This is needed to run braid-server.

### Step 3:  Install MongoDB

Braid server requires a place to store persistent information and uses MongoDB for this.  Mongo is free and easy to use.  And you have multiple options for how to use it.  You can install and run mongo on the same server as your braid server.  Or you can install Mongo on one or more other machines and point braid to those servers.  Or you can use one of several [Mongo hosting services](http://www.quora.com/What-is-the-best-mongodb-hosting).  

Assuming you want a simple place to start, [install mongo](http://docs.mongodb.org/manual/installation/) on the same server with braid.  Once installed, open a shell and type 'mongod' to start mongo.  Braid's default configuration assumes this configuration and will look for mongo running on localhost:27017.

### Step 4: Install braid-server

Having installed node.js, you already have 'npm' installed, and this is the easiest way to install braid-server and its dependencies:

```
npm install braid-server -g
```

Note that if you may need administrator privileges to do this, so on MacOS, for example, you may need to prefix this with 'sudo'.

### Step 5: Configure DNS

Domain Name Services (DNS) need to be configured for your domain so that clients and other servers will be able to find your new server when they are trying to interoperate via braid protocols.  Depending on your domain, there are different ways in which DNS entries are updated.  If you acquired your domain from Network Solutions or GoDaddy, for example, you can visit their site and reconfigure DNS entries yourself. 

In our example, you will need to add three new SRV records for your domain.  As we said, let's suppose your new server's hostname is braid.example.org.  We assume that you have already added an A record for that server.  And remember that your server must have a publicly accessible IP address if you want to federate with other braid servers.  

```
_braidclients._tcp.example.org. 86400 IN SRV 10 60 25555 braid.example.org.
_braidservers._tcp.example.org. 86400 IN SRV 10 60 25557 braid.example.org.
_braidfiles._tcp.example.org. 86400 IN SRV 10 60 25559 braid.example.org.
```

The first record tells braid clients that want to access the example.org domain that they should go to port 25555 on braid.example.org.  The second tells other braid servers that they can federate with example.org by contacting port 25557 on braid.example.org.  The third record tells clients and servers that want to exchange files for example.org to use port 25559 on braid.example.org.  Visit [wikipedia](https://en.wikipedia.org/wiki/SRV_record) to learn more about SRV records.

### Step 6:  Install an SSL certificate for your domain

All communications between braid clients, your braid server, and other braid servers are encrypted using SSL.  This requires that your server have an [SSL/TLS certificate](https://en.wikipedia.org/wiki/Transport_Layer_Security) for your domain.  You can obtain a certificate from a number of different authorities such as Verisign.  Or you can create and sign your own certificate using OpenSSL.  Read [this](http://www.akadia.com/services/ssh_test_certificate.html) to learn more.

### Step 7:  Configure Braid Server

With any text editor, create a configuration file needed by braid server.  The file will look something like this:

```
{
        "domain": "example.org",
	"mongo" : {
		"mongoUrl" : "mongodb://localhost:27017/braid_{domain}",
		"options" : {}
	},
	"ssl" : {
		"key": "/path/to/your/ssl.key",
		"cert": "/path/to/your/ssl.crt"
	},
	"client" : {
		"enabled" : true,
		"ssl" : false,
		"port" : 25555,
		"hello" : {
		}
	},
	"federation" : {
		"enabled" : true,
		"ssl" : false,
		"port" : 25557,
		"idleInSeconds" : 300,
		"hello" : {
		}
	},
	"fileServer" : {
		"port" : 25559
	},
	"bot" : {
                "enabled" : true,
		"inventoryRequestDelay": 15000
	}
}
```

The main things to configure are:  1) your domain name (replacing 'example.org'); and 2) the location of your SSL key and certificate files.  

Save this configuration file in a convenient location.  Let's suppose you save it at /usr/local/etc/braid-config.json.

### Step 8: Start braid-server

To run braid server, from a command shell, 

```
$ braid-server -c /usr/local/etc/braid-config.json
```

However, if braid-server ever stops for some reason, you may want to have it automatically restarted.  We recommend using [forever](https://www.npmjs.com/package/forever).   

### Step 9: Test

You should now be able to install a braid client and check that it can connect to your new domain.  (Remember that DNS changes can take some time to propagate.)

Also, you should check to see that federation is working correctly.  You can do this by exchanging messages with another braid domain.  For example, you can ping 'braid.io' which will require that your server successfully federates with the server at braid.io.


Problems?  Questions?  Open an issue here.