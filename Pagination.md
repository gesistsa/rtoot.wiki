Unlike many packages, this package doesn't support auto-pagination. It is because

1. The status ID is a string. According to the API document, the status ID is "string (cast from an integer but not guaranteed to be a number)". We can't assume the status ID is parsable to an integer.
2. Auto-pagination can incur a lot of API calls to Mastodon instances (most of them are community-run).

However, if you really need to get more than one page of results, you can do it manually. Functions with `max_id` and `limit` support pagination.

