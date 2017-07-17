# Services provided
* GTS
* Wi-fi Battle Tower / Subway
* Trainer profiles and quizzes in Wi-fi Plaza

# Protocol
Little endian byte ordering is assumed unless stated otherwise. Communications are done with gamestats2.gs.nintendowifi.net over http port 80. Every conversation proceeds as follows:

1. Game sends request to http://gamestats2.gs.nintendowifi.net/path/to/handler.asp?pid=`pid`
2. Server responds with `token` in the HTTP body.
3. Game sends request to http://gamestats2.gs.nintendowifi.net/path/to/handler.asp?pid=`pid`&hash=`hash`&data=`requestPayload`
4. Server responds with `responsePayload` in the HTTP body.

* `pid` is the **first** GameSpy profile ID your cartridge has been assigned. (It only changes if you restart your game.)
* `token` is a random string of 32 characters from the ranges, a-z, A-Z, and 0-9.
* `hash` is a hash of the above token computed using SHA1(`salt` + `token`), encoded in lowercase hex.
* `salt` is a constant string specific to the service you're accessing.
* `requestPayload` is the binary request data, encoded using the urlsafe_base64 algorithm. This is the same as standard base64 except instead of `+` and `\`, you use `-` and `_`, respectively. It may be encrypted. (see below)
* `responsePayload` is the binary response data, raw.

The client always uses GET, never sends data in the HTTP body, and doesn't check the server's HTTP response headers other than content-length. Depending on the version of the protocol, `requestPayload` and `responsePayload` may have special formatting requirements.

## Request encryption
The first 4 bytes of the `requestPayload` (`encodedChecksum`) represent a checksum used to seed the RNG used for encryption. The seed is calculated as follows:

    checksum = (endianFlip(encodedChecksum) ^ checksumSecret) & 65535
    seed = checksum | (checksum << 16)

`endianFlip` reverses byte order to little endian, `^` is a bitwise XOR operator, `&` is a bitwise AND operator, `|` is a bitwise OR operator, and `<<` is a left bit shift, ie. towards more significant places.

The RNG is iterated as follows:

    rand[-1] = seed
    rand[n] = (rand[n-1] * X + Y) % Z

X, Y, and Z are secret constants, `%` is the modulo operator, i.e. remainder after division.

The requestPayload past the first 4 bytes is encoded/decoded as follows:

    requestClear[n + 4] = rand[n] ^ ((requestPayload[n + 4] >> 16) & 255)

`&` is a bitwise AND operator, `^` is a bitwise XOR operator, and `>>` is a right bit shift, ie. towards less significant places.

# Diamond & Pearl server

Constant|Value
----|----
salt|sAdeqWo3voLeC5r16DYv
X|0x45
Y|0x1111
Z|0x80000000
checksumSecret|0x4a3b2c1d

This is the only server contacted by Diamond and Pearl. It provides GTS and Wi-fi Battle Tower to all the Generation IV games. The request format is:

Start|End|Type|Value
----|----|----|----
0x00|0x03|int32|Checksum
0x04|0x07|int32|pid
0x08|||Request data (see below)

The response is raw binary data.

## Requests
### /pokemondpds/worldexchange/info.asp
Request format: 0 bytes

Response format: 2 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x01|int16|Unknown, always 1

This is the first request made to the GTS. Its purpose is presumably to check that the service is up before doing any actual requests.

### /pokemondpds/common/setProfile.asp
Request format: 100 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x00|byte|[[Version|Versions]]
0x01|0x01|byte|[[Language|Languages]]
0x02|0x02|byte|[[Country|Countries and Regions]]
0x03|0x03|byte|[[Region|Countries and Regions]]
0x04|0x07|int32|Trainer ID
0x08|0x17|[[Gen4 String|Generation 4 string encoding]]|Trainer Name
0x18|0x63|?|Unknown

Response format: 8 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x07|?|All 0x00

This request is made just after info.asp by **Platinum, HeartGold, and SoulSilver only** before doing any other GTS or battle tower requests. It seems to be for keeping track of basic trainer profile details on the server. The significance of the 8 byte response is unknown. Note that as the name "common" might suggest, this request is shared between GTS and battle tower, unlike their info.asp requests.

### /pokemondpds/worldexchange/result.asp
Request format: 0 bytes

Response format - no Pokémon in the system: 2 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x01|int16|5

Response format - existing Pokémon in the system, untraded: 2 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x01|int16|4

Response format - traded Pokémon arriving: 292 bytes

Start|End|Type|Value
----|----|----|----
0x00|0x0123|GTS record|Contains arriving Pokémon data

This response is done after `info.asp` (D/P) or `setProfile.asp` (Pt/HG/SS) and is used to obtain information about the player's offer's status. Depending on the status, it will either return a 16-bit response code or a complete GTS record structure. This record will contain the *inbound* Pokémon data, have its `isExchanged` flag set to `0x01`, have the trainer name and other trainer info changed to match the player who exchanged the Pokémon, and the `timeDeposited` and `timeExchanged` fields will be populated, but the rest of the structure (species, level, wanted species, etc.) is left the same as what you put in.

### /pokemondpds/worldexchange/get.asp

### /pokemondpds/worldexchange/delete.asp

### /pokemondpds/worldexchange/return.asp

### /pokemondpds/worldexchange/post.asp

### /pokemondpds/worldexchange/post_finish.asp

### /pokemondpds/worldexchange/search.asp

### /pokemondpds/worldexchange/exchange.asp

### /pokemondpds/worldexchange/exchange_finish.asp

### /pokemondpds/battletower/info.asp

### /pokemondpds/battletower/roomnum.asp

### /pokemondpds/battletower/download.asp

### /pokemondpds/battletower/upload.asp

## Conversations

### GTS

### Battle Tower

# Platinum server

Constant|Value
----|----
salt|uLMOGEiiJogofchScpXb
X|0x244fd
Y|0x6015
Z|0x10000000
checksumSecret|0x5b440e7e

This server is used in Wi-fi Plaza in Pokémon Platinum, HeartGold, and SoulSilver. The request format differs from the D/P server in that there's an added field for length. The response also has a hash at the end.

# Black & White server

Constant|Value
----|----
salt|HZEdGCzcGGLvguqUEKQN
X|0x1d935
Y|0x2dd5
Z|0x08*
checksumSecret|0x2db842b2

This server functions similarly to the D/P server, only for Generation 5. It has the request length field and response hash, just like the Platinum server. *Note that the low Z constant completely nullifies the encryption by zeroing all the bits actually used in the pad. (whoops!)