# Services provided
* GTS
* Wi-fi Battle Tower / Subway
* Trainer profiles and quizzes in Wi-fi Plaza

# Protocol
Communications are done with gamestats2.gs.nintendowifi.net over http port 80. Every conversation proceeds as follows:

1. Game sends request to gamestats2.gs.nintendowifi.net/path/to/handler.asp?pid=`pid`
2. Server responds with `token` in the HTTP body.
3. Game sends request to gamestats2.gs.nintendowifi.net/path/to/handler.asp?pid=`pid`&hash=`hash`&data=`requestPayload`
4. Server responds with `responsePayload` in the HTTP body.

`pid` is the **first** GameSpy profile ID your cartridge has been assigned. (It only changes if you restart your game.)

`token` is a random string of 32 characters in the range, a-z, A-Z, or 0-9.

`hash` is a hash of the above token computed using SHA1(`salt` + `token`)

`salt` is a constant string specific to the service you're accessing.

`requestPayload` is the binary request data, encoded using the urlsafe_base64 algorithm. This is the same as standard base64 except instead of `+` and `\`, you use `-` and `_`, respectively.

`responsePayload` is the binary response data, raw.


The client always uses GET, never sends data in the HTTP body, and doesn't check the server's HTTP response headers other than content-length. Depending on the version of the protocol, `requestPayload` and `responsePayload may have special formatting requirements.