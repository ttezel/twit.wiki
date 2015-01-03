# Frequently Asked Questions

## Why doesn't `tweet.id` contain the correct id? ([#126](https://github.com/ttezel/twit/issues/126#issuecomment-68569460))

_TLDR:_ JavaScript does not support such big numbers without losing precision, do use `tweet.id_str` instead.

_Explanations:_ current JavaScript implementations follow the [IEEE 754 standard](http://en.wikipedia.org/wiki/IEEE_floating_point) and therefore represents numeric values as double precision 64 bit floating point numbers. Those bits are split in three parts:

- value: __52 bits__
- exponent: __11 bits__
- sign: __1 bit__

This allows to store at most 53 bits, thus being too small to store Twitter ids which are 64 bit unsigned integers. Therefore when the Twitter API messages are parsed (using `JSON.parse`), it only stores a numeric approximation of the tweet id. The precise value is still accessible at `tweet.id_str` as a string (hence unaltered).

Read more on this topic:

- [Twitter article](https://dev.twitter.com/overview/api/twitter-ids-json-and-snowflake) about this flaw
- [W3School page](http://www.w3schools.com/js/js_numbers.asp) on JavaScript numbers

If you really need to support huge numbers, look forward for libraries like [bignumbers.js](https://github.com/MikeMcl/bignumber.js) and rely on `tweet.id_str`.