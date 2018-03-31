The inputs for the bot are split up into two distinct groups, `ValuedInput` and `BooleanInput`. These types will probably grow in the future.

### ValuedInput

A valued input is used to measure a value, and the trigger for acting upon that input. Every ValuedInput will take the form: 

```yaml

[input name]:
   value: [trigger value]
   condition: [trigger condition]

```

A `trigger value` is an integer number. There are six `trigger conditions` available:

1. `less`
2. `less_equal`
3. `equal`
4. `greater_equal`
5. `greater`
6. `not_equal`

These trigger conditions are relatively straight-forward. One word of warning, do not set `equal` and `not_equal` conditions on fast moving values, such as karma count. The bot will probably not be capable of catching the exact moment a user hits 69 comment karma on your subreddit. These conditions are meant for slow moving values, such as the number of times on r/all for example.

_Note: There is a range modifier that lets you capture a range of values, but it's not fully tested yet. It's undocumented so please don't try to use it._

#### Input names: 

1. `maximum_all_rank`
2. `maximum_sub_rank`
3. `link_score`
4. `comment_score`
5. `total_comment_score`




