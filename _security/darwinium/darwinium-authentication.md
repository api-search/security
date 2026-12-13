---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods described in Darwinium documentation
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Darwinium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Darwinium declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Darwinium
provider_slug: darwinium
scheme_count: 2
schemes:
- evidence: For added convenience and security, Darwinium's APIs use Mutual TLS authentication in place of API keys and other tokens.
  name: Mutual TLS
  type: mtls
- evidence: Marketplace integrations and custom snippets often need an API key, token or password to call another service.
  how_to_obtain: Store the credential in AWS Secrets Manager or Cloudflare Secrets Store and map it to a Darwinium secret name.
  name: API key (retrieved from secret store)
  type: apiKey
slug: darwinium-authentication
source_filename: darwinium-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.darwinium.com/docs/marketplace-connect-credentials.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.darwinium.com/docs/marketplace-connect-credentials.md\nsources:\n- https://docs.darwinium.com/docs/marketplace-connect-credentials.md\n- https://docs.darwinium.com/v1/docs/setting-up-certificates\n- https://docs.darwinium.com/docs/marketplace-connect-credentials\n- https://docs.darwinium.com/docs/quick-start.md\ndescription: Authentication methods described in Darwinium documentation\nschemes:\n- type: mtls\n  name: Mutual TLS\n  evidence: For added convenience and security, Darwinium's APIs use Mutual TLS authentication in place of API keys and other tokens.\n- type: apiKey\n  name: API key (retrieved from secret store)\n  evidence: Marketplace integrations and custom snippets often need an API key, token or password to call another service.\n  how_to_obtain: Store the credential in AWS Secrets Manager or Cloudflare Secrets Store and map it to a Darwinium secret name.\n\
  docs: https://docs.darwinium.com/docs/marketplace-connect-credentials.md\n"
source_yaml_url: https://artifacts.apis.io/darwinium/authentication/darwinium-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Security
- Fraud Prevention
- Digital Identity
- API Platform
---
