---
api_specs:
- filename: solidus-labs-address-api-api-openapi.yml
  format: yaml
  label: Solidus Labs Address API
  slug: solidus-labs-address-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-address-api-api-openapi.yml
- filename: solidus-labs-corrections-api-openapi.yml
  format: yaml
  label: Solidus Labs Corrections API
  slug: solidus-labs-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-corrections-api-openapi.yml
- filename: solidus-labs-latest-api-openapi.yml
  format: yaml
  label: Solidus Labs Latest API
  slug: solidus-labs-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-latest-api-openapi.yml
- filename: solidus-labs-scams-api-openapi.yml
  format: yaml
  label: Solidus Labs Scams API
  slug: solidus-labs-scams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-scams-api-openapi.yml
- filename: solidus-labs-token-api-api-openapi.yml
  format: yaml
  label: Solidus Labs Token API
  slug: solidus-labs-token-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-token-api-api-openapi.yml
- filename: solidus-labs-webhooks-api-api-openapi.yml
  format: yaml
  label: Solidus Labs Webhooks API
  slug: solidus-labs-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solidus-labs/openapi/solidus-labs-webhooks-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: soliduslabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 11:55:13 2027 GMT
  host: www.soliduslabs.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: tokensniffer.readme.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 16:49:02 2027 GMT
  host: tokensniffer.com
  hsts: null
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
name: Solidus Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Solidus Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Solidus Labs
provider_slug: solidus-labs
slug: solidus-labs-domain-security
source_filename: solidus-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.soliduslabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tokensniffer.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: tokensniffer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 16:49:02 2027 GMT\n  hsts: null\ndomains:\n- domain: soliduslabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solidus-labs/security/solidus-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- RegTech
- Trade Surveillance
- Market Integrity
- Transaction Monitoring
- Digital Assets
- Cryptocurrency
- Blockchain
- Token Security
- Scam Detection
- Smart Contracts
- AML
- Web3
- DeFi
---
