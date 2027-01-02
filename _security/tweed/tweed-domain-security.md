---
api_specs:
- filename: tweed-assets-api-openapi.yml
  format: yaml
  label: Tweed Assets API
  slug: tweed-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-assets-api-openapi.yml
- filename: tweed-audit-event-mappings-api-openapi.yml
  format: yaml
  label: Tweed Audit Event Mappings API
  slug: tweed-audit-event-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-audit-event-mappings-api-openapi.yml
- filename: tweed-auth-api-openapi.yml
  format: yaml
  label: Tweed Auth API
  slug: tweed-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-auth-api-openapi.yml
- filename: tweed-blockchains-api-openapi.yml
  format: yaml
  label: Tweed Blockchains API
  slug: tweed-blockchains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-blockchains-api-openapi.yml
- filename: tweed-checkout-api-openapi.yml
  format: yaml
  label: Tweed Checkout API
  slug: tweed-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-checkout-api-openapi.yml
- filename: tweed-contracts-api-openapi.yml
  format: yaml
  label: Tweed Contracts API
  slug: tweed-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-contracts-api-openapi.yml
- filename: tweed-items-api-openapi.yml
  format: yaml
  label: Tweed Items API
  slug: tweed-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-items-api-openapi.yml
- filename: tweed-payouts-api-openapi.yml
  format: yaml
  label: Tweed Payouts API
  slug: tweed-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-payouts-api-openapi.yml
- filename: tweed-platform-webhooks-api-openapi.yml
  format: yaml
  label: Tweed Platform Webhooks API
  slug: tweed-platform-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-platform-webhooks-api-openapi.yml
- filename: tweed-rate-api-openapi.yml
  format: yaml
  label: Tweed Rate API
  slug: tweed-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-rate-api-openapi.yml
- filename: tweed-tickets-api-openapi.yml
  format: yaml
  label: Tweed Tickets API
  slug: tweed-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweed/openapi/tweed-tickets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: paytweed.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- host: www.paytweed.com
  https: false
  https_record:
    present: false
- host: docs.paytweed.com
  https: false
  https_record:
    present: false
- host: api-console.paytweed.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tweed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tweed, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Tweed
provider_slug: tweed
slug: tweed-domain-security
source_filename: tweed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paytweed.com\n  https_record:\n    present: false\n  https: false\n- host: docs.paytweed.com\n  https_record:\n    present: false\n  https: false\n- host: api-console.paytweed.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: paytweed.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tweed/security/tweed-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Payments
- Cryptocurrency
- Wallets
- NFT
- Blockchain
- Web3
- Checkout
---
