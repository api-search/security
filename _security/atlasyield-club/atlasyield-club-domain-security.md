---
api_specs:
- filename: atlasyield-club-basket-api-openapi.yml
  format: yaml
  label: AtlasYield Basket API
  slug: atlasyield-club-basket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-basket-api-openapi.yml
- filename: atlasyield-club-catalog-api-openapi.yml
  format: yaml
  label: AtlasYield Catalog API
  slug: atlasyield-club-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-catalog-api-openapi.yml
- filename: atlasyield-club-gas-api-openapi.yml
  format: yaml
  label: AtlasYield Gas API
  slug: atlasyield-club-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-gas-api-openapi.yml
- filename: atlasyield-club-portfolio-api-openapi.yml
  format: yaml
  label: AtlasYield Portfolio API
  slug: atlasyield-club-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-portfolio-api-openapi.yml
- filename: atlasyield-club-scores-api-openapi.yml
  format: yaml
  label: AtlasYield Scores API
  slug: atlasyield-club-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-scores-api-openapi.yml
- filename: atlasyield-club-vaults-api-openapi.yml
  format: yaml
  label: AtlasYield Vaults API
  slug: atlasyield-club-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atlasyield-club/openapi/atlasyield-club-vaults-api-openapi.yml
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
  domain: atlasyield.club
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 19:17:41 2027 GMT
  host: atlasyield.club
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 14:59:24 2027 GMT
  host: docs.atlasyield.club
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
- cert_expires: Mar 15 18:41:41 2027 GMT
  host: api.atlasyield.club
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AtlasYield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AtlasYield, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AtlasYield
provider_slug: atlasyield-club
slug: atlasyield-club-domain-security
source_filename: atlasyield-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atlasyield.club\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:17:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.atlasyield.club\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:59:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.atlasyield.club\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 18:41:41 2027 GMT\n  hsts: null\ndomains:\n- domain: atlasyield.club\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atlasyield-club/security/atlasyield-club-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Yield
- Risk Management
- Analytics
- Onchain
---
