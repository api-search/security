---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: Zilliqa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zilliqa declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: Zilliqa
provider_slug: zilliqa
scheme_count: 0
schemes: []
slug: zilliqa-authentication
source_filename: zilliqa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Zilliqa authentication\ngenerated: '2026-12-01'\nmethod: none\nsource: https://dev.zilliqa.com/zilliqa2/endpoints/\ndocs: https://dev.zilliqa.com/zilliqa2/endpoints/\nschemes: []\nnote: The public JSON-RPC endpoints listed on the Endpoints page are given as plain URLs. The docs describe no API key, token or OAuth. Writes are authorized by signing the transaction itself, not by API credentials. Non-EVM transactions use Schnorr signatures over secp256k1 (CreateTransaction carries pubKey and signature), and EVM transactions use ECDSA (eth_sendRawTransaction).\ntransaction_signing:\n  evm: ECDSA over secp256k1 (eth_sendRawTransaction)\n  non_evm: Schnorr over secp256k1 (CreateTransaction pubKey + signature)\n  source: https://dev.zilliqa.com/zilliqa2/changes/\n"
source_yaml_url: https://artifacts.apis.io/zilliqa/authentication/zilliqa-authentication.yml
summary_line: 0 schemes
tags:
- Company
- Blockchain
- Layer 2
- Ethereum
- JSON-RPC
- Smart Contracts
- Digital Identity
- Cryptocurrency
---
