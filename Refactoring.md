# Friendship refactor

The friendship system on the backend was first implemented in [PR #44](https://github.com/tezkerek/minniebooks/pull/44).
It added a `FriendRequest` entity and a many-to-many `friend` relationship on the `User` entity.

For the client, sending a friend request and accepting the friend request were the same operation.
When Alice would `POST` a friend request to Bob, the backend would first check if Bob had already sent a friend request to Alice.
* If he had, the `FriendRequest(from=Bob, to=Alice)` row would be deleted, and a friend relation between the two `User` entities would be inserted.
* Otherwise it would insert a `FriendRequest(from=Alice, to=Bob)` row as usual.

**Refactor reason:** This implementation necessitates two tables, one to store the requests and one to store the many-to-many relationship.

[Issue #55](https://github.com/tezkerek/minniebooks/issues/55) was created.

## Refactor

The changes were implemented in [PR #56](https://github.com/tezkerek/minniebooks/pull/56/).

The `FriendRequest` entity was eliminated, and the many-to-many relationship was extended into the `Friendship` intermediate entity. It has foreign keys to the two friends, as well as a `status` column that indicates whether the request was accepted or is pending.

There are now distinct routes to send a request and to accept a request:
* `POST /api/friend-requests/` creates the pending `Friendship` entity.
* `PUT /api/friend-requests/{request-id}` accepts the request.

**Advantages:**
* One less table in the database
* Less confusing API