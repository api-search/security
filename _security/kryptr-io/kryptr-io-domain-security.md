---
api_specs:
- filename: kryptr-io-dashboard-api-openapi.yml
  format: yaml
  label: kryptr.io Dashboard API
  slug: kryptr-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-dashboard-api-openapi.yml
- filename: kryptr-io-dashboard-wallets-api-openapi.yml
  format: yaml
  label: kryptr.io Dashboard wallets API
  slug: kryptr-io-dashboard-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-dashboard-wallets-api-openapi.yml
- filename: kryptr-io-public-api-openapi.yml
  format: yaml
  label: kryptr.io Public API
  slug: kryptr-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-public-api-openapi.yml
- filename: kryptr-io-swaps-api-openapi.yml
  format: yaml
  label: kryptr.io Swaps API
  slug: kryptr-io-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-swaps-api-openapi.yml
- filename: kryptr-io-transfers-api-openapi.yml
  format: yaml
  label: kryptr.io Transfers API
  slug: kryptr-io-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-transfers-api-openapi.yml
- filename: kryptr-io-wallets-api-openapi.yml
  format: yaml
  label: kryptr.io Wallets API
  slug: kryptr-io-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kryptr-io/openapi/kryptr-io-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kryptr.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 16:00:56 2027 GMT
  host: kryptr.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: kryptr.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kryptr.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: kryptr.io
provider_slug: kryptr-io
slug: kryptr-io-domain-security
source_filename: kryptr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kryptr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 16:00:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kryptr.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kryptr-io/security/kryptr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Wallets
- Payments
- Crypto Wallet
- API
- Multi‑Chain
- Developer Tools
---
