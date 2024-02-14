# Solana

| Logo                                                                                                          | Name                                      | Code  | cryptotrackr Docs                                                                      | Exchange Docs                                 | Source Code                                                                    |
|------------|------------|------------|------------|------------|------------|
| ![solana](https://raw.githubusercontent.com/TrevorFrench/cryptotrackr/main/man/figures/solana.png)                                                                                           | [Solana](https://solana.com/)                    | solana             | [📜](https://github.com/TrevorFrench/cryptotrackr/wiki/Solana)         | [🏢](https://docs.solana.com/)                                                                         | [/R/solana.R](https://github.com/TrevorFrench/cryptotrackr/blob/main/R/solana.R)                         |

## Functions:

solana_api_call, solana_assemble_key_pair, solana_assemble_list, solana_assemble_request_body, solana_get_signature_for_address, solana_get_account_info, solana_get_block_height, solana_get_health, solana_get_version, solana_get_supply, solana_get_identity, solana_get_inflation_rate, solana_get_genesis_hash, solana_get_recent_prioritization_fees, solana_get_slot, solana_get_block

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

## solana_assemble_key_pair

-   **Parameters:** (key, pair)

    -   key: the key for your key pair
    -   pair: the pair for your key pair

-   **Returns:** your key pair if it exists or a blank string if it doesn't exist

-   The following example returns an empty character.

``` r
limit <- NULL
limit <- solana_assemble_key_pair('limit', limit)
```

## solana_assemble_list

-   **Parameters:** (character_vector)

    -   character_vector: the character vector used to create the config object

-   **Returns:** your config object

-   The following example returns a request body as defined by specified parameters in preparation for an API call.

``` r
jsonrpc <- solana_assemble_key_pair('jsonrpc', jsonrpc)
id <- solana_assemble_key_pair('id', id)
method <- solana_assemble_key_pair('method', method)
params <- solana_assemble_key_pair('params', params)
character_vector <- c(jsonrpc, id, method, params)
body <- solana_assemble_list(character_vector)
request_body <- paste('{', body, '}', sep = '')
```

## solana_assemble_request_body

-   **Parameters:** (jsonrpc, id, method, params)

    -   jsonrpc: the jsonrpc for your request body

    -   id: the id for your request body

    -   method: the method for your request body

    -   params: the parameters for your request body

-   **Returns:** the request body for your solana API call

-   The following example assembles your request body in preparation for your API call.

``` r
limit <- solana_assemble_key_pair('limit', limit)
params <- paste('["',address,'", {',limit,'}]', sep = '')
request_body <- solana_assemble_request_body('2.0', 'null', 'getSignaturesForAddress', params)
```

## solana_get_signature_for_address

-   **Parameters:** (url, address, limit)

    -   url: the RPC url for your API call

    -   address: the address for which you're retrieving signatures

    -   limit: maximum transaction signatures to return (between 1 and 1,000). Default is 1,000.

-   **Returns:** signatures for confirmed transactions that include the given address in their accountKeys list. Returns signatures backwards in time from the provided signature or most recent confirmed block

-   The following example retrieves the signature for the "Vote111111111111111111111111111111111111111" address.

``` r
url <- "https://api.devnet.solana.com"
address <- "Vote111111111111111111111111111111111111111"
data <- solana_get_signature_for_address(url,address)
```

## solana_get_account_info

-   **Parameters:** (url, pubkey)

    -   url: the RPC url for your API call

    -   pubkey: the pubkey for which you're retrieving account info

-   **Returns:** all information associated with the account of provided Pubkey

-   The following example returns all information associated with the "vines1vzrYbzLMRdu58ou5XTby4qAqVRLmqo36NKPTg" pubkey.

``` r
url <- "https://api.devnet.solana.com"
pubkey <- "vines1vzrYbzLMRdu58ou5XTby4qAqVRLmqo36NKPTg"
data <- solana_get_account_info(url, pubkey)
```

## solana_get_block_height

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the current block height of the node

-   The following example retrieves the block height for the devnet node.

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_block_height(url)
```

## solana_get_health

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the current health of the node.

-   The following example returns the current health of the devnet node.

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_health(url)
```

## solana_get_version

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the current Solana version running on the node

-   The following example returns the current Solana version for the devnet node.

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_version(url)
```

## solana_get_supply

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** information about the current supply.

-   The following example returns information about the current supply.

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_supply(url)
```

## solana_get_identity

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the identity pubkey for the current node

-   The following example returns the identity pubkey for the devnet node

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_identity(url)
```

## solana_get_inflation_rate

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the specific inflation values for the current epoch

-   The following example returns the inflation values associated with the current epoch

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_inflation_rate(url)
```

## solana_get_genesis_hash

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the genesis hash

-   The following example returns the genesis hash

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_genesis_hash(url)
```

## solana_get_recent_prioritization_fees

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** a list of prioritization fees from recent blocks.

-   The following example returns recent prioritization fees

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_recent_prioritization_fees(url)
```

## solana_get_slot

-   **Parameters:** (url)

    -   url: the RPC url for your API call

-   **Returns:** the slot that has reached the given or default commitment level.

-   The following example returns the slot that has reached the given or default commitment level

``` r
url <- "https://api.devnet.solana.com"
data <- solana_get_slot(url)
```

## solana_get_block

-   **Parameters:** (url)

    -   url: the RPC url for your API call
    -   slot: slot number, as u64 integer

-   **Returns:** identity and transaction information about a confirmed block in the ledger.

-   The following example returns the identity and transaction information about a confirmed block associated with the specified slot.

``` r
url <- "https://api.devnet.solana.com"
slot <- solana_get_slot(url)
data <- solana_get_block(url, slot)
```