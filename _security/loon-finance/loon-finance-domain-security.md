---
api_specs:
- filename: loon-finance-attestations-api-openapi.yml
  format: yaml
  label: Loon Finance Attestations API
  slug: loon-finance-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loon-finance/openapi/loon-finance-attestations-api-openapi.yml
- filename: loon-finance-issuances-api-openapi.yml
  format: yaml
  label: Loon Finance Issuances API
  slug: loon-finance-issuances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loon-finance/openapi/loon-finance-issuances-api-openapi.yml
- filename: loon-finance-supply-api-openapi.yml
  format: yaml
  label: Loon Finance Supply API
  slug: loon-finance-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loon-finance/openapi/loon-finance-supply-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: loon.finance
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 19 16:13:29 2027 GMT
  host: loon.finance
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
name: Loon Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loon Finance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Loon Finance
provider_slug: loon-finance
slug: loon-finance-domain-security
source_filename: loon-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loon.finance\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:13:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: loon.finance\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loon-finance/security/loon-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Stablecoins
- Cryptocurrency
- Payments
- Canada
- Digital Dollar
- Blockchain
- Transparency
- Stablecoin Issuance
---
