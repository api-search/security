---
api_specs:
- filename: airstack-casts-api-openapi.yml
  format: yaml
  label: Airstack Casts API
  slug: airstack-casts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-casts-api-openapi.yml
- filename: airstack-hubevents-api-openapi.yml
  format: yaml
  label: Airstack HubEvents API
  slug: airstack-hubevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-hubevents-api-openapi.yml
- filename: airstack-links-api-openapi.yml
  format: yaml
  label: Airstack Links API
  slug: airstack-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-links-api-openapi.yml
- filename: airstack-onchainevents-api-openapi.yml
  format: yaml
  label: Airstack OnChainEvents API
  slug: airstack-onchainevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-onchainevents-api-openapi.yml
- filename: airstack-reactions-api-openapi.yml
  format: yaml
  label: Airstack Reactions API
  slug: airstack-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-reactions-api-openapi.yml
- filename: airstack-storage-api-openapi.yml
  format: yaml
  label: Airstack Storage API
  slug: airstack-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-storage-api-openapi.yml
- filename: airstack-submitmessage-api-openapi.yml
  format: yaml
  label: Airstack SubmitMessage API
  slug: airstack-submitmessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-submitmessage-api-openapi.yml
- filename: airstack-usernames-api-openapi.yml
  format: yaml
  label: Airstack Usernames API
  slug: airstack-usernames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-usernames-api-openapi.yml
- filename: airstack-validatemessage-api-openapi.yml
  format: yaml
  label: Airstack ValidateMessage API
  slug: airstack-validatemessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-validatemessage-api-openapi.yml
- filename: airstack-verifications-api-openapi.yml
  format: yaml
  label: Airstack Verifications API
  slug: airstack-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-verifications-api-openapi.yml
- filename: airstack-webhooks-api-openapi.yml
  format: yaml
  label: Airstack Webhooks API
  slug: airstack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-webhooks-api-openapi.yml
- filename: airstack-fids-api-openapi.yml
  format: yaml
  label: Airstack FI Ds API
  slug: airstack-fids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-fids-api-openapi.yml
- filename: airstack-user-data-api-openapi.yml
  format: yaml
  label: Airstack User Data API
  slug: airstack-user-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airstack/openapi/airstack-user-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: airstack.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Mar  6 22:19:21 2027 GMT
  host: airstack.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 19:13:13 2027 GMT
  host: docs.airstack.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 09:53:46 2027 GMT
  host: api.airstack.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Airstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Airstack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Airstack
provider_slug: airstack
slug: airstack-domain-security
source_filename: airstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airstack.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 22:19:21 2027 GMT\n  hsts: false\n- host: docs.airstack.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:13:13 2027 GMT\n  hsts: false\n- host: api.airstack.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:53:46 2027 GMT\n  hsts: false\ndomains:\n- domain: airstack.xyz\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airstack/security/airstack-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Web3
- Blockchain
- GraphQL
- NFT
- Tokens
- On-Chain Data
- Ethereum
- Polygon
- Base
- ENS
- POAP
- Social Graph
- Wallets
- Identity
---
