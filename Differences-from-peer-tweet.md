elm-peer-tweet took huge inspiration from [peer-tweet](https://github.com/lmatteis/peer-tweet), but it is actually a rewrite with some important differences.

- Followers are a separate structure: on peer-tweet, a follower is an item in the middle of the tweets linked list, this is inefficient because you would have to download all tweets to get someone's following list, [read more about it here](https://github.com/lmatteis/peer-tweet/issues/6). Elm-peer-tweet uses a separated linked list that holds up to 20 followers hashes at a time.

- No base58: peer-tweet encodes the followers hashes with base58, elm-peer-tweet does not. Using base58 would reduce the hash size from 40 to 20 bytes, but this doesn't bring a lot of advantages, only make it more difficult for others to implement.

- Timestamp is in milliseconds rather than minutes: milliseconds is the default way of saving a timestamp in many other systems, those tiny saved bytes by using minutes also does not pay, so elm-peer-tweet uses milliseconds.

- Elm handles most of the things, JS is just used for encoding and contacting the DHT network.

- Only encode data when publishing/downloading, so it's easier for debugging.

- JS Tests: all javascript code is covered by tests, because javascript is very unsafe.

- Elm Tests: there are some elm tests for the most complicated cases, it does not cover everything because I'm still trying to figure out what to test, what to leave to the type system, when it eases the refactoring, when it actually hardens it and so on.
