---
api_specs:
- filename: x2y2-chain-api-openapi.yml
  format: yaml
  label: X2Y2 Chain API
  slug: x2y2-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-chain-api-openapi.yml
- filename: x2y2-contracts-api-openapi.yml
  format: yaml
  label: X2Y2 Contracts API
  slug: x2y2-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-contracts-api-openapi.yml
- filename: x2y2-events-api-openapi.yml
  format: yaml
  label: X2Y2 Events API
  slug: x2y2-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-events-api-openapi.yml
- filename: x2y2-general-api-openapi.yml
  format: yaml
  label: X2Y2 General API
  slug: x2y2-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-general-api-openapi.yml
- filename: x2y2-loan-api-openapi.yml
  format: yaml
  label: X2Y2 Loan API
  slug: x2y2-loan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-loan-api-openapi.yml
- filename: x2y2-offer-api-openapi.yml
  format: yaml
  label: X2Y2 Offer API
  slug: x2y2-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-offer-api-openapi.yml
- filename: x2y2-offers-api-openapi.yml
  format: yaml
  label: X2Y2 Offers API
  slug: x2y2-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-offers-api-openapi.yml
- filename: x2y2-orders-api-openapi.yml
  format: yaml
  label: X2Y2 Orders API
  slug: x2y2-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x2y2/openapi/x2y2-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: x2y2.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: x2y2.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 02:49:17 2027 GMT
  host: x2y2.io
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
- cert_expires: Feb 27 09:52:07 2027 GMT
  host: docs.x2y2.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: loan-api.x2y2.org
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: X2Y2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for X2Y2, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: X2Y2
provider_slug: x2y2
slug: x2y2-domain-security
source_filename: x2y2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: x2y2.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:49:17 2027 GMT\n  hsts: false\n- host: docs.x2y2.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:52:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: loan-api.x2y2.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: x2y2.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: x2y2.org\n  dnssec: false\n  dnssec_validated: false\n\
  \  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/x2y2/security/x2y2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NFT
- Ethereum
- Marketplace
- Blockchain
- Web3
- Collectibles
- Trading
---
