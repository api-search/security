---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Eugo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eugo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Eugo
provider_slug: eugo-io
scheme_count: 1
schemes:
- applies_to: eugo-io:eugo-hpc
  description: Every Eugo cluster runs with Ray's token authentication on, so a connection needs the cluster's token. eugo.hpc.use_auth_token_file(path) must be called before eugo.hpc.init(...); a RAY_AUTH_TOKEN environment variable wins over the file.
  location: file or RAY_AUTH_TOKEN environment variable
  name: ray-cluster-token
  type: token
slug: eugo-io-authentication
source_filename: eugo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.eugo.io/docs/guides/eugo-hpc-api.md\ndocs: https://docs.eugo.io/docs/guides/eugo-hpc-api/#authenticating-with-a-token-file\nschemes:\n- name: ray-cluster-token\n  type: token\n  location: file or RAY_AUTH_TOKEN environment variable\n  description: Every Eugo cluster runs with Ray's token authentication on, so a connection needs the cluster's token.\n    eugo.hpc.use_auth_token_file(path) must be called before eugo.hpc.init(...); a RAY_AUTH_TOKEN environment variable\n    wins over the file.\n  applies_to: eugo-io:eugo-hpc\nsummary: No HTTP API is documented. eugo.hpc uses Ray token authentication; pairbench is a local tool with no credentials.\n"
source_yaml_url: https://artifacts.apis.io/eugo-io/authentication/eugo-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- High Performance Computing
- Cloud Computing
- Amazon Web Services
- Benchmarking
- MCP
- Developer Tools
- GPU
---
