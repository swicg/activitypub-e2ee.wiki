ActivityPub servers are responsible for providing a few services to the clients. However most of the processing in an ActivityPub E2EE application happens in the [client](https://github.com/swicg/activitypub-e2ee/wiki/Implementing-MLS-in-ActivityPub).

# ActivityPub API

For E2EE clients to interoperate with different servers, a common API is required. For ActivityPub, that API is the ActivityPub Social API, sometimes called "client to server" or "C2S".

The ActivityPub API Task Force of the Social CG has a draft [Basic Profile](https://swicg.github.io/activitypub-api/basicprofile) for supporting the ActivityPub API.

# Delivery

To support ActivityPub E2EE, servers need to allow the [message types](https://swicg.github.io/activitypub-e2ee/mls#types) defined for MLS: `PublicMessage`, `PrivateMessage`, `KeyPackage`, `GroupInfo`, and `Welcome`. Some ActivityPub servers block or do not allow `Create` activities with unrecognized `object` types.

# Key package management

To track key packages for an actor, the [keyPackages](https://swicg.github.io/activitypub-e2ee/mls#keyPackages) property is needed on the actor.

The server can ship with `keyPackages` available by default. Alternatively the server can allow a `Create` activity with a `Collection` object, plus an `Update` of the actor object to set the `keyPackages` property to the new collection value.

The `keyPackages` collection must be readable by the public.

# `messages` collection

The messages collection should only be readable by the actor.

Clients can read the `inbox` of an actor to find all MLS-related messages. This can be inefficient, especially if MLS messages are sparse.

The server should maintain a [messages](https://swicg.github.io/activitypub-e2ee/mls#messages) collection for the actor, where all received MLS-related messages are stored.

# conversation tracking

To maintain an official ordering of messages, a [conversation](https://swicg.github.io/activitypub-e2ee/mls#conversation) property is added to the message object. The server can track all received messages that have a particular `conversation` and put them in this reverse-chronological collection, ordered by insertion time.

A new conversation collection should be created <TBD>.

# seekItem

Supporting the [seekitem](https://swicg.github.io/activitypub-api/seekitem) feature for the `messages`, `conversation` and `inbox` collections can greatly improve the performance of E2EE clients.

# server-sent events (SSE)

Supporting the [sse](https://swicg.github.io/activitypub-api/sse) feature for the `messages`, `conversation` and `inbox` collections can greatly improve the user interface of E2EE clients.

# Typeahead search

Supporting the [autocomplete](https://swicg.github.io/activitypub-api/autocomplete) feature in clients can make it much easier for the user to input usernames for mentions or invitations.