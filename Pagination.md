Unlike many packages, this package doesn't support auto-pagination. It is because

1. The status ID is a string. According to the API documentation, the status ID is "string (cast from an integer but not guaranteed to be a number)". We can't assume the status ID is parsable to an integer.
2. Auto-pagination can incur a lot of API calls to Mastodon instances (most of them are community-run).

However, if you really need to get more than one page of results, you can do it manually. Functions with `max_id` and `limit` support pagination.

For example, the following gets 4 pages from `get_hashtag_timeline`. The idea is to make the oldest status ID the `max_id` of the next call.

``` r
require(rtoot)
#> Loading required package: rtoot
require(tidyverse)
#> Loading required package: tidyverse
## Most instances won't support `limit` > 40

max_id <- NULL
output <- tibble::tibble()
for (i in 1:4) {
    res <- get_hashtag_timeline(hashtag = "ichbinhanna", max_id = max_id, 
    limit = 40, instance = "mastodon.social")
    output <- rbind(res, output)
    max_id <- res %>% arrange(created_at) %>% head(1) %>% pull(id)
    Sys.sleep(5)
}
output
#> # A tibble: 160 × 29
#>    id          uri   created_at          content visib…¹ sensi…² spoil…³ reblo…⁴
#>    <chr>       <chr> <dttm>              <chr>   <chr>   <lgl>   <chr>     <int>
#>  1 1082708020… http… 2022-05-09 07:28:48 "<p>Ic… public  FALSE   ""            3
#>  2 1082667525… http… 2022-05-08 14:19:00 "<p>RT… public  FALSE   ""            0
#>  3 1082625336… http… 2022-05-07 20:26:03 "<p>Ne… public  FALSE   ""            5
#>  4 1082624827… http… 2022-05-07 20:13:04 "<p><s… public  FALSE   ""            1
#>  5 1082622217… http… 2022-05-07 19:06:38 "<p>Ah… public  FALSE   ""            1
#>  6 1082440552… http… 2022-05-04 14:06:44 "<p><s… public  FALSE   ""            1
#>  7 1082316872… http… 2022-05-02 09:41:23 "<p><s… public  FALSE   ""            0
#>  8 1082102990… http… 2022-04-28 15:02:09 "<p><s… public  FALSE   ""            1
#>  9 1082091424… http… 2022-04-28 10:07:55 "<p>So… public  FALSE   ""            5
#> 10 1082090579… http… 2022-04-28 09:46:28 "<p>We… public  FALSE   ""            5
#> # … with 150 more rows, 21 more variables: favourites_count <int>,
#> #   replies_count <int>, url <chr>, in_reply_to_id <chr>,
#> #   in_reply_to_account_id <chr>, language <chr>, text <lgl>,
#> #   application <I<list>>, poll <I<list>>, card <I<list>>, account <list>,
#> #   reblog <I<list>>, media_attachments <I<list>>, mentions <I<list>>,
#> #   tags <list>, emojis <I<list>>, favourited <lgl>, reblogged <lgl>,
#> #   muted <lgl>, bookmarked <lgl>, pinned <lgl>, and abbreviated variable …
```

<sup>Created on 2022-11-07 by the [reprex package](https://reprex.tidyverse.org) (v2.0.1)</sup>