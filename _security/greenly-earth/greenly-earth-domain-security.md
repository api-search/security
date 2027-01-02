---
api_specs:
- filename: greenly-earth-alternatives-api-openapi.yml
  format: yaml
  label: Greenly Alternatives API
  slug: greenly-earth-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-alternatives-api-openapi.yml
- filename: greenly-earth-live-api-openapi.yml
  format: yaml
  label: Greenly Live API
  slug: greenly-earth-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-live-api-openapi.yml
- filename: greenly-earth-offsetprojects-api-openapi.yml
  format: yaml
  label: Greenly Offset Projects API
  slug: greenly-earth-offsetprojects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-offsetprojects-api-openapi.yml
- filename: greenly-earth-ready-api-openapi.yml
  format: yaml
  label: Greenly Ready API
  slug: greenly-earth-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-ready-api-openapi.yml
- filename: greenly-earth-transactions-api-openapi.yml
  format: yaml
  label: Greenly Transactions API
  slug: greenly-earth-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-transactions-api-openapi.yml
- filename: greenly-earth-users-api-openapi.yml
  format: yaml
  label: Greenly Users API
  slug: greenly-earth-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-users-api-openapi.yml
- filename: greenly-earth-purchase-categories-api-openapi.yml
  format: yaml
  label: Greenly Purchase Categories API
  slug: greenly-earth-purchase-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greenly-earth/openapi/greenly-earth-purchase-categories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: greenly.earth
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar  9 17:56:33 2027 GMT
  host: greenly.earth
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 03:51:03 2027 GMT
  host: api.greenly.earth
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Greenly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greenly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Greenly
provider_slug: greenly-earth
slug: greenly-earth-domain-security
source_filename: greenly-earth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greenly.earth\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:56:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.greenly.earth\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:51:03 2027 GMT\n  hsts: null\ndomains:\n- domain: greenly.earth\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greenly-earth/security/greenly-earth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Carbon Accounting
- Carbon Footprint
- Carbon Analytics
- Greenhouse Gas
- GHG Protocol
- Scope 1
- Scope 2
- Scope 3
- Sustainability
- ESG
- Climate
- CSRD
- CBAM
- EUDR
- SBTi
- TCFD
- EcoVadis
- Bilan Carbone
- Life Cycle Assessment
- Carbon Offsets
- Small Business
- Fintech
- Transaction Enrichment
---
