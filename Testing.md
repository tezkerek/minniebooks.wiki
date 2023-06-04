Three Django unit tests were added in [PR #97](https://github.com/tezkerek/minniebooks/pull/97).

One tests that the `Friendship.annotate_status` method correctly annotates a queryset of users with their friendship status in relation to another user.

The other two test that the `Book.objects.with_rating` and `Book.annotate_rating` methods correctly annotate a queryset of books with their average review rating.