# Solana

| Logo                                                                                                          | Name                                      | Code  | cryptotrackr Docs                                                                      | Exchange Docs                                 | Source Code                                                                    |
|------------|------------|------------|------------|------------|------------|
| ![paxos](https://user-images.githubusercontent.com/1294454/27822159-66153620-60ad-11e7-89e7-005f6d7f3de0.jpg) | [Paxos (itBit)](https://paxos.com/itbit/) | paxos | [/docs/paxos.md](https://github.com/TrevorFrench/cryptotrackr/blob/main/docs/paxos.md) | [🏢](https://developer.paxos.com/docs/v2/api) | [/R/paxos.R](https://github.com/TrevorFrench/cryptotrackr/blob/main/R/paxos.R) |

## Functions:

solana_api_call, solana_assemble_key_pair, solana_assemble_list, solana_assemble_request_body, solana_get_signature_for_address, solana_get_account_info, solana_get_block_height, solana_get_health, solana_get_version, solana_get_supply, solana_get_identity, solana_get_inflation_rate, solana_get_genesis_hash

## solana_api_call 

-   **Parameters:** (url, request_body)

    -   url: the RPC url for your API call

    -   request_body: the request body for your API call

-   **Returns:** data from your Solana API call

-   The following example passes the devnet RPC URL along with a request body for the "getBlockHeight" method and stores the resulting data in a variable named "data".

``` r
url <- "https://api.devnet.solana.com"
request_body <-
  solana_assemble_request_body('"2.0"', 'null', '"getBlockHeight"', NULL)
data <- solana_api_call(url, request_body)
```