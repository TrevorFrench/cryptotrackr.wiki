# Solana

| Logo                                                                                                          | Name                                      | Code  | cryptotrackr Docs                                                                      | Exchange Docs                                 | Source Code                                                                    |
|------------|------------|------------|------------|------------|------------|
| ![solana](https://raw.githubusercontent.com/TrevorFrench/cryptotrackr/main/man/figures/solana.png)                                                                                           | [Solana](https://solana.com/)                    | solana             | [📜](https://github.com/TrevorFrench/cryptotrackr/wiki/Solana)         | [🏢](https://docs.solana.com/)                                                                         | [/R/solana.R](https://github.com/TrevorFrench/cryptotrackr/blob/main/R/solana.R)                         |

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

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_account_info

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_block_height

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_health

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_version

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_supply

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_identity

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_inflation_rate

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```

## solana_get_genesis_hash

-   **Parameters:** (url)

    -   url: the RPC url for your API call

    -   

-   **Returns:** 

-   The following example 

``` r
url <- "https://api.devnet.solana.com"
```