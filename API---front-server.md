## General

The server returns JSON for successful answers and also for ones that result in errors. If it is an error message, then a "code" field will be present. The codes used represent regular HTTP error codes, for instance the code `500` is used if the server fails to process your request, and `400` in case you send invalid data to the server.

The JSON schemas for the returned data are all described at [yablo.checkjson](https://github.com/g-p-g/yablo/blob/master/yablo/checkjson.py). Consider checking it if you want to know more details about what exactly is returned and the examples are not sufficient.


## Endpoints

The endpoints described next are in relation to the base url for the yablo front server. If it's running at https://example.com, then a query request to it would be `curl -X GET https://example.com/?q=hello`.

### Query

Use this to query the blockchain. Queries supported include blocks (by height or hash) and transactions.

* **`GET` /?q=**term

### Events

These are used to subscribe/unsubscribe to events.

* **`POST` /watch**, parameters:
  * **callback**: a string describing the url that will receive POST requests for this event
  * **address**: a string describing the address to watch, or the "newblock" string to watch for new blocks, or the "discblock" for watch to blocks that get removed from the main chain
* **`POST` /watch/cancel**, parameters:
  * **id**: a string containing the event id received from a **/watch**

## Usage considering `yablo.api`

1. Get yablo: `git clone https://github.com/g-p-g/yablo`
2. Install dependencies: `pip install -r requirements.txt -U`
3. Open `yablo.cfg` and change `front_server` to point to a yablo front server
4. Send requests!

### Example

```python
import json
from yablo import api

result = api.query('best block')
print json.dumps(result, indent=2)
```

```json
{
  "query": [
    "custom", 
    "lastblock"
  ], 
  "data": {
    "merkleroot": "d89cdb6d1d6092450a1f1a5ec4bd362ebad997bd1503ca18a788ab93b3af7877", 
    "nonce": 2378905344, 
    "previousblockhash": "00000000d28971313e7ebb809dad91c74ecdd84929d5c0a7e727904be9104418", 
    "hash": "000000007b3120ca79293397b42bbcb7d1ecea92da7fab9166a90eb647372142", 
    "version": 2, 
    "height": 323781, 
    "difficulty": 1, 
    "nextblockhash": "", 
    "time": 1424669290, 
    "rawtx": [
      {
        "vout": [
          {
            "scriptPubKey": {
              "reqSigs": 1, 
              "type": "pubkey", 
              "addresses": [
                "n3AQ8Vqsmu98jeZbEKDhx1T2s41LMs1nmr"
              ]
            }, 
            "value": 25.0020169, 
            "n": 0
          }
        ], 
        "blockhash": "000000007b3120ca79293397b42bbcb7d1ecea92da7fab9166a90eb647372142", 
        "vin": [
          {
            "sequence": 4294967295
          }
        ], 
        "txid": "713d8b95a4cc8f3bba29e3ce6ee87b3af243bf3a5d14c179c093dbec4c9a1554", 
        "blocktime": 1424669290, 
        "version": 1, 
        "time": 1424669290, 
        "locktime": 0
      },
      ...
    ], 
    "bits": "1d00ffff", 
    "size": 10045
  }
}
```
