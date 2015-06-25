One of the key pieces of braid is the ability for apps to share "tiles".  Tiles enable the possibility of distributed state without requiring any centralized server.  This is important in a federated system like braid.  Each endpoint keeps a copy of a tile, and the protocol ensures that all copies of the tile will remain in sync with each other.

## Tiles:  Distributed Shared App State with Mutations

A tile contains a set of shared state information:  members, properties, record collections, and files.  To ensure that all copies of a tile remain in sync, the information exchanged between tile participants is not state information itself, but rather 'mutations' to the state.  Whenever any party changes the state of the tile, it sends a mutation message to all other parties describing that change, that 'mutation', if you will.  As long as all parties apply the same mutations in the same order, then all copies of the tile are guaranteed to remain in sync.  Of course, in a setting without a central authority, it is impossible to avoid race conditions.  Two parties may make changes at about the same time, and the mutations may be applied in different order by different parties.  Braid solves this by requiring that all mutations be timestamped and that all parties apply mutations in order based on timestamp.  If a mutation is received that predates one that has already been applied, then the recent mutation(s) must be rolled back before the new mutation is applied, and then the later mutations can be re-applied.  Mutations are all described in a way that is reversible, so that it is easy to do this rollback/re-apply operation.

## Exchanging tiles

The first step in having a distributed tile is sharing it.  This is done using a tile-share message.  This offers a copy of the base tile descriptor to the recipient.  The tile has not been changed.  The sender has simply made the recipient aware of the existence of the tile.  No response is required.

```js
{
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [{userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'}],
   type: 'cast', 
   request: 'tile-share', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
      appId: 'bc7eb9bd-a2e1-47a3-a078-e5595bf51b63',
      appVersion: 1,
      pendingMutationCount: 9,
      createdBy: {userId: 'joe', domain: 'example.org'},
      created: 1435255741647,
      members: [
         {userId: 'joe', domain: 'example.org'},
         {userId: 'carol', domain: 'example.org'}
      ]
   }
}
```

Joe has told Bob about a tile he has.  It is now up to Bob to decide whether he wants to do anything about it.  Bob decides that he'd like to get on the tile, so he sends a tile-accept message back to Joe.

```js
{
   id: 124,
   from: {userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'},
   to: [{userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'}],
   type: 'cast', 
   request: 'tile-accept', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec'
   }
}
```

At this point, Bob has the tile.  Actually, Bob just has the basic information about the tile, but none of the state information.  (The member list in the tile-share message is for information purposes only, to help Bob decide whether to accept the tile.  Theoretically, Bob should consider that the tile has no members until he receives mutations to add those members.)  He will get that state information because Joe will respond to the tile-accept message by sending all of the mutations for that tile to Bob.  Also, by convention, when someone accepts your offer to share a tile with them, you will add them as a member of the tile.  So an additional mutation will also be sent (to Bob and all other tile members) that adds Bob as a member.  

## Sending mutations

Whether someone has just accepted a tile, or someone is making a change later to a tile, the way to share this information with the other tile members, is to send a mutation.  As an example, let's look at the mutation caused by adding Bob as a member of the tile. 

```js
{
   id: 531,
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [
         {userId: 'joe', domain: 'example.org'},
         {userId: 'carol', domain: 'example.org'},
         {userId: 'bob', domain: 'widgetcorp.com'}
       ],
   type: 'cast', 
   request: 'tile-mutation', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
      mutationId: '32f5f443-8d01-4210-810a-0c3f9c29ad0f',
      created: 1435255750243,
      originator: {userId: 'joe', domain: 'example.org'},
      action: 'member-add',
      value: {member: {userId: 'bob', domain: 'widgetcorp.com'}}
   }
}
```

First, the tile-mutation message is multicast to all tile members.  And note that the recipient addresses do not contain resources, implying that this message will be delivered to all active sessions for all of those recipients.  The mutation data identifies the tile and provides information about the mutation.  Every mutation has a globally unique ID (UUID) to ensure uniqueness.  The 'created' field is UTC time in milliseconds since 1970 so that everyone sorts mutations in the same order.  (If two endpoints initiate a mutation with identical timestamps, then originator (as a string representation) is used as a secondary sort.)  The mutation action in this case is 'member-add' and the nature of the value depends on that action.  In this case, the value is a descriptor of the member being added -- i.e., their address.

So Joe has made a change to the tile, adding Bob as a member, and sent that mutation to all tile members.  But what happens if Carol is not currently online?  Or what if Joe is offline when he decides to add Bob to the tile?  Braid deals with these issues, allowing anyone to be online or offline at any time (or even connected in 'islands' -- where two subsets of users, for example, can talk to each other, but not to the other subset).  It requires some additional messages.

## Tile inventory

To deal with online/offline scenarios, braid allows any user to request an inventory of shared tiles from any other endpoint.  This is done by sending a tile-inventory request.

```js
{
   id: 535,
   from: {userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'},
   to: [{userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'}],
   type: 'request', 
   request: 'tile-inventory', 
   data: {
      summaries: [
         {
            tileId:  '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
            appId:  'bc7eb9bd-a2e1-47a3-a078-e5595bf51b63',
            appVersion: 1,
            mutationCount: 10,
            stateHash: 239483956,
            latestMutationId: '32f5f443-8d01-4210-810a-0c3f9c29ad0f'
         }
      ]
   }
}

{
   id: 535,
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [{userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'}],
   type: 'reply', 
   request: 'tile-inventory', 
   data: {
      missingTiles: [
         {
            tileId:  '2febf179-5a67-4d2c-9bcc-b1929955b2cd',
            appId:  'bc7eb9bd-a2e1-47a3-a078-e5595bf51b63',
            appVersion: 1,
            mutationCount: 31,
            stateHash: 3843843835,
            latestMutationId: 'e3112739-295e-46ae-b22d-b9fb9cb24659'
         }
      ],
      mismatchedTiles: [],
      upgradeAvailability: []
   }
}
```

Bob has sent a list of tile summaries that he has and believes he shares with Joe.  Joe reviews all of the tiles that he has in common in Bob and replies with inconsistencies he finds.  In this example, Joe has found one tile that he has on which Bob is listed as a member, but that Bob has not reported in his tile-inventory request.  So he adds a summary of that tile to the 'missingTiles' list in his reply.  

We'll discuss 'mismatchedTiles' and 'upgradeAvailability' later.  

For now, Bob has discovered that Joe is holding a tile that he doesn't seem to have on his device but on which he is a member.  So he will issue a tile-accept for that tile, which will cause Joe to send him all of the mutations for that tile so that he can get up to date.  Note that since Bob is already a member of that tile, this won't result in Joe making any change to the tile, but simply sending the mutations to Bob.

It is up to each client to decide how and when to send tile-inventory messages.  Typically, they will send them to their contacts when they come online.  However, to avoid redundant information being exchanged, it is recommended that synchronization be completed with one contact before moving onto the next.  Some clients may also wish to periodically send tile-inventory requests to deal with unusual cases where messages have been lost somehow.

Regardless, all braid clients are required to response to tile-inventory requests that they receive.  It is important, though, that one tile-inventory request does not cause another one to be sent -- at least not immediately.  Otherwise, this can cause a cascade of inventory exchanges. 

## Tile mismatches

In the example above, Joe reported back to Bob about a missing tile, but no mismatched tiles.  Suppose that Joe had found the tile that Bob had reported, but found that Joe's version of the tile was in a different state?  In this case, Joe adds a tile summary to the list of mismatched tiles as shown in this example.

```js

(request omitted for clarity)

{
   id: 548,
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [{userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'}],
   type: 'reply', 
   request: 'tile-inventory', 
   data: {
      missingTiles: [],
      mismatchedTiles: [
         {
            tileId:  '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
            appId:  'bc7eb9bd-a2e1-47a3-a078-e5595bf51b63',
            appVersion: 1,
            mutationCount: 13,
            stateHash: 3847288535,
            latestMutationId: '7f784cd6-3f9d-4b11-90fa-7ef14298e6a1',
            remoteMutation: {
               match: true,
               available: true
            }
         }
      ],
      upgradeAvailability: []
   }
}
```

In this example, Bob had reported a tile to Joe in his tile-inventory request that Joe found among his tiles.  But Joe's version of that tile did not match -- based on the latestMutationId and the stateHash.  Joe believes that he has mutations that Bob does not have and/or vice versa.  How do we ensure that they get to the same state?

In the worst case, Joe and Bob each have some of the tile mutations, but neither has all of them.  In that case, Bob will need to ask Joe for a complete list of his mutations and will need to get him to send the ones that Bob doesn't have.  (Joe will need to do the same, but may do this as part of his own tile-inventory exchange.)

```js
{
   id: 541,
   from: {userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'},
   to: [{userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'}],
   type: 'request', 
   request: 'tile-mutation-list', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
      deliverFull: false,
      includeDependencies: false
   }
}

{
   id: 541,
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [{userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'}],
   type: 'reply', 
   request: 'tile-mutation-list', 
   data: {
      tileId:
      descriptors: [
         {
            id:  '612587d2-6296-43ec-95d3-8a6c8f25d4d6',
            stateHash: 141948299
         },
... (omitted for clarity)
         {
            id:  'ec02bca6-84fb-4a81-b373-280628e6a8c0',
            stateHash: 2092349234
         },
      ]
   }
}
```

Note that 'deliverFull' is false.  This tells Joe that Bob only wants a list of mutations -- not to be sent them all.  With these mutation descriptors, Bob can now compare against the mutations he has for this tile based on the mutation IDs.  The 'stateHash' values summarize the state of the tile as of that mutation.  In this way, it becomes possible for someone to spot where the tile states diverge -- suggesting a missing mutation on one side or the other, for example.

Bob can now make a request for any specific mutation that Joe has reported, but that Bob is missing.

```js
{
   id: 542,
   from: {userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'},
   to: [{userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'}],
   type: 'cast', 
   request: 'tile-mutation-resend', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
      mutationId: 'ec02bca6-84fb-4a81-b373-280628e6a8c0'
   }
}
```

Joe will receive this message and will send the requested mutation to Bob using a tile-mutation message.  (Remember that there is no problem receiving multiple copies of a mutation or receiving them out-of-order.  Mutation processing will resolve any problems arising from this.)

We've talked about where Joe and Bob each have some but not the same mutations.  But a much more common case is where one of the two of them has more mutations than the other.  Let's take the case where Bob has simply fallen behind and Joe has extra mutations that Bob does not yet have.  This can easily be discovered because Joe can check to see if he has a mutation that matches the latestMutationId in Bob's tile summary, and that the stateHash associated with that mutation is the same as his for that mutation.  That means that any mutations after that that Joe has are the ones that Bob will need.  Bob can simply ask Joe to send him all mutations after the latest mutation that Bob has.

```js
{
   id: 541,
   from: {userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'},
   to: [{userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'}],
   type: 'request', 
   request: 'tile-mutation-list', 
   data: {
      tileId: '1d31fb69-b1e9-495f-8db1-49b0ffad6dec',
      startingAfter: '7f784cd6-3f9d-4b11-90fa-7ef14298e6a1',
      deliverFull: true,
      includeDependencies: true
   }
}

{
   id: 541,
   from: {userId: 'joe', domain: 'example.org', resource: 'c9e82405-3720-40aa-bc5b-98b29938b07e'},
   to: [{userId: 'bob', domain: 'widgetcorp.com', resource: '98a1e37c-bdc4-4a24-9c88-408a22d92853'}],
   type: 'reply', 
   request: 'tile-mutation-list', 
   data: {
      tileId:
      descriptors: [
         {
            id:  '8930085f-cfde-43d3-ad3a-2834906f63a8',
            stateHash: 141948299
         },
... (omitted for clarity)
         {
            id:  'ec02bca6-84fb-4a81-b373-280628e6a8c0',
            stateHash: 2092349234
         },
      ]
   }
}
```

In this case, a smaller number of descriptors are returned and because 'deliverFull' was true, Joe will also send a tile-mutation message for each one of these.  Bob will then be up to date on the tile.



