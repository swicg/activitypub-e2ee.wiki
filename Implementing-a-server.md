Most of the processing in an ActivityPub E2EE application happens at the client layer. However, ActivityPub servers are responsible for providing a few services to the clients to make the 

# ActivityPub API

For E2EE clients to interoperate with different servers, a common API is required. For ActivityPub, that API is the ActivityPub Social API, sometimes called "client to server" or "C2S".

The ActivityPub API Task Force of the Social CG has a draft [Basic Profile](https://swicg.github.io/activitypub-api/basicprofile) for supporting the ActivityPub API.

# Delivery

Some ActivityPub servers block `Create` activities with unrecognized `object` types. To support ActivityPub E2EE, these servers need to allow the [message types](https://swicg.github.io/activitypub-e2ee/mls#types) defined for MLS: `PublicMessage`, `PrivateMessage`, `KeyPackage`, `GroupInfo`, and `Welcome`.

# Key package management

To track key packages for an actor, the [keyPackages](https://swicg.github.io/activitypub-e2ee/mls#keyPackages) property is needed on the actor.

The server can ship with `keyPackages` available by default. Alternatively, the server can allow a `Create` activity with a `Collection` object, plus an `Update` of the actor object to set the `keyPackages` property to the new collection value.

# `messages` collection

# conversation tracking

# seekItem

# server-sent events (SSE)

# 

