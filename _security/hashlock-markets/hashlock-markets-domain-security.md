---
api_specs:
- filename: hashlock-markets-assets-api-openapi.yml
  format: yaml
  label: Hashlock Markets Assets API
  slug: hashlock-markets-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-assets-api-openapi.yml
- filename: hashlock-markets-keys-api-openapi.yml
  format: yaml
  label: Hashlock Markets Keys API
  slug: hashlock-markets-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-keys-api-openapi.yml
- filename: hashlock-markets-me-api-openapi.yml
  format: yaml
  label: Hashlock Markets Me API
  slug: hashlock-markets-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-me-api-openapi.yml
- filename: hashlock-markets-rfqs-api-openapi.yml
  format: yaml
  label: Hashlock Markets Rfqs API
  slug: hashlock-markets-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-rfqs-api-openapi.yml
- filename: hashlock-markets-swaps-api-openapi.yml
  format: yaml
  label: Hashlock Markets Swaps API
  slug: hashlock-markets-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-swaps-api-openapi.yml
- filename: hashlock-markets-threads-api-openapi.yml
  format: yaml
  label: Hashlock Markets Threads API
  slug: hashlock-markets-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-threads-api-openapi.yml
- filename: hashlock-markets-tx-api-openapi.yml
  format: yaml
  label: Hashlock Markets Tx API
  slug: hashlock-markets-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-tx-api-openapi.yml
- filename: hashlock-markets-wallets-api-openapi.yml
  format: yaml
  label: Hashlock Markets Wallets API
  slug: hashlock-markets-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-wallets-api-openapi.yml
- filename: hashlock-markets-webhooks-api-openapi.yml
  format: yaml
  label: Hashlock Markets Webhooks API
  slug: hashlock-markets-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hashlock.markets
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar 10 23:14:36 2027 GMT
  host: hashlock.markets
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:03:43 2027 GMT
  host: docs.hashlock.markets
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 11 06:44:39 2027 GMT
  host: api.hashlock.markets
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hashlock Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hashlock Markets, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Hashlock Markets
provider_slug: hashlock-markets
slug: hashlock-markets-domain-security
source_filename: hashlock-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hashlock.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:14:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hashlock.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:03:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hashlock.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 06:44:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hashlock.markets\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hashlock-markets/security/hashlock-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Cryptocurrency
- Atomic Swap
- Non-custodial
- Cross-Chain
---
