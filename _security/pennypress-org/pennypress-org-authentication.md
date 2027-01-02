---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pennypress-org-attestation-api-openapi.yml
  format: yaml
  label: Penny Press Attestation API
  slug: pennypress-org-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-attestation-api-openapi.yml
- filename: pennypress-org-changelog-api-openapi.yml
  format: yaml
  label: Penny Press Changelog API
  slug: pennypress-org-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-changelog-api-openapi.yml
- filename: pennypress-org-common-cents-api-openapi.yml
  format: yaml
  label: Penny Press Common Cents API
  slug: pennypress-org-common-cents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-common-cents-api-openapi.yml
- filename: pennypress-org-essays-api-openapi.yml
  format: yaml
  label: Penny Press Essays API
  slug: pennypress-org-essays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-essays-api-openapi.yml
- filename: pennypress-org-glossary-api-openapi.yml
  format: yaml
  label: Penny Press Glossary API
  slug: pennypress-org-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-glossary-api-openapi.yml
- filename: pennypress-org-health-api-openapi.yml
  format: yaml
  label: Penny Press Health API
  slug: pennypress-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-health-api-openapi.yml
- filename: pennypress-org-kit-json-api-openapi.yml
  format: yaml
  label: Penny Press Kit.json API
  slug: pennypress-org-kit-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-kit-json-api-openapi.yml
- filename: pennypress-org-lexicon-api-openapi.yml
  format: yaml
  label: Penny Press Lexicon API
  slug: pennypress-org-lexicon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-lexicon-api-openapi.yml
- filename: pennypress-org-llms-txt-api-openapi.yml
  format: yaml
  label: Penny Press Llms.txt API
  slug: pennypress-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-llms-txt-api-openapi.yml
- filename: pennypress-org-read-api-openapi.yml
  format: yaml
  label: Penny Press Read API
  slug: pennypress-org-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-read-api-openapi.yml
- filename: pennypress-org-robots-txt-api-openapi.yml
  format: yaml
  label: Penny Press Robots.txt API
  slug: pennypress-org-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-robots-txt-api-openapi.yml
- filename: pennypress-org-scribed-api-openapi.yml
  format: yaml
  label: Penny Press Scribed API
  slug: pennypress-org-scribed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-scribed-api-openapi.yml
- filename: pennypress-org-sign-api-openapi.yml
  format: yaml
  label: Penny Press Sign API
  slug: pennypress-org-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-sign-api-openapi.yml
- filename: pennypress-org-sitemap-xml-api-openapi.yml
  format: yaml
  label: Penny Press Sitemap.xml API
  slug: pennypress-org-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-sitemap-xml-api-openapi.yml
- filename: pennypress-org-skill-md-api-openapi.yml
  format: yaml
  label: Penny Press Skill.md API
  slug: pennypress-org-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-skill-md-api-openapi.yml
- filename: pennypress-org-well-known-api-openapi.yml
  format: yaml
  label: Penny Press .well Known API
  slug: pennypress-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-well-known-api-openapi.yml
- filename: pennypress-org-witness-api-openapi.yml
  format: yaml
  label: Penny Press Witness API
  slug: pennypress-org-witness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennypress-org/openapi/pennypress-org-witness-api-openapi.yml
auth_types:
- other
description: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Penny Press Authentication
name_suffix: Authentication
oauth_flows: []
overview: Penny Press secures its APIs with other across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Penny Press
provider_slug: pennypress-org
scheme_count: 1
schemes:
- evidence: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'
  how_to_obtain: Read `/.well-known/x402` for price and recipient, pay the USDC amount on Base (eip155:8453), then retry the request with the payment signature.
  name: x402 payment signature
  type: other
slug: pennypress-org-authentication
source_filename: pennypress-org-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pennypress.org/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pennypress.org/.well-known/oauth-authorization-server\nsources:\n- https://www.pennypress.org/.well-known/oauth-authorization-server\n- https://www.pennypress.org/.well-known/oauth-protected-resource\n- https://www.pennypress.org/auth.md\ndescription: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'\nschemes:\n- type: other\n  name: x402 payment signature\n  evidence: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'\n  how_to_obtain: Read `/.well-known/x402` for price and recipient, pay the USDC amount on Base (eip155:8453), then retry the request with the\n    payment signature.\nnote: Penny Press does not provide OAuth, API keys, or other standard authentication mechanisms.\ndocs: https://www.pennypress.org/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/pennypress-org/authentication/pennypress-org-authentication.yml
summary_line: other · 1 scheme
tags:
- Company
- Essays
- Open Data
- Freedom
- Education
---
