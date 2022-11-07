Unlike many packages, this package doesn't support auto-pagination. It is because

1. The status ID is a string. According to the API documentation, the status ID is "string (cast from an integer but not guaranteed to be a number)". We can't assume the status ID is parsable to an integer.
2. Auto-pagination can incur a lot of API calls to Mastodon instances (most of them are community-run).

However, if you really need to get more than one page of results, you can do it manually. Functions with `max_id` and `limit` support pagination.

For example, the following gets 4 pages from `get_hashtag_timeline`. The idea is to make the oldest status ID the `max_id` of the next call.

``` r
require(rtoot)
#> Loading required package: rtoot
## Most instances won't support `limit` > 40

max_id <- NULL
output <- tibble::tibble()
for (i in 1:4) {
    res <- get_hashtag_timeline(hashtag = "ichbinhanna", max_id = max_id,
                                limit = 40, instance = "mastodon.social")
    output <- rbind(res, output)
    max_id <- min(res$created_at)
    Sys.sleep(5)
}
#> Warning: Unknown or uninitialised column: `created_at`.
#> Warning in min(res$created_at): no non-missing arguments to min; returning Inf
#> Warning: Unknown or uninitialised column: `created_at`.
#> Warning in min(res$created_at): no non-missing arguments to min; returning Inf
#> Warning: Unknown or uninitialised column: `created_at`.
#> Warning in min(res$created_at): no non-missing arguments to min; returning Inf
output
#> # A tibble: 40 × 29
#>    id          uri   created_at          content visib…¹ sensi…² spoil…³ reblo…⁴
#>    <chr>       <chr> <dttm>              <chr>   <chr>   <lgl>   <chr>     <int>
#>  1 1093043148… http… 2022-11-07 20:04:43 "<p>Qu… public  FALSE   ""            2
#>  2 1093042707… http… 2022-11-07 19:35:13 "<p>Wa… public  FALSE   ""            1
#>  3 1093032195… http… 2022-11-07 15:25:50 "<p>So… public  FALSE   ""            0
#>  4 1093023541… http… 2022-11-07 11:46:01 "<p><s… public  FALSE   ""            1
#>  5 1093020217… http… 2022-11-07 10:21:33 "<p><a… public  FALSE   ""            0
#>  6 1093017231… http… 2022-11-07 09:05:38 "<p><s… public  FALSE   ""            0
#>  7 1093016645… http… 2022-11-07 08:50:43 "<p><s… public  FALSE   ""            0
#>  8 1093015489… http… 2022-11-07 08:21:19 "<p><s… public  FALSE   ""            1
#>  9 1093015070… http… 2022-11-07 08:10:40 "<p>Ei… public  FALSE   ""            7
#> 10 1093013471… http… 2022-11-07 07:30:00 "<p>Vo… public  TRUE    "#IchB…       3
#> # … with 30 more rows, 21 more variables: favourites_count <int>,
#> #   replies_count <int>, url <chr>, in_reply_to_id <chr>,
#> #   in_reply_to_account_id <chr>, language <chr>, text <lgl>,
#> #   application <I<list>>, poll <I<list>>, card <I<list>>, account <list>,
#> #   reblog <I<list>>, media_attachments <I<list>>, mentions <I<list>>,
#> #   tags <list>, emojis <I<list>>, favourited <lgl>, reblogged <lgl>,
#> #   muted <lgl>, bookmarked <lgl>, pinned <lgl>, and abbreviated variable …
```

<sup>Created on 2022-11-07 by the [reprex package](https://reprex.tidyverse.org) (v2.0.1)</sup>