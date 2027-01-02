---
api_specs:
- filename: bandcamp-account-api-openapi.yml
  format: yaml
  label: Bandcamp Account API
  slug: bandcamp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandcamp/openapi/bandcamp-account-api-openapi.yml
- filename: bandcamp-merch-orders-api-openapi.yml
  format: yaml
  label: Bandcamp Merch Orders API
  slug: bandcamp-merch-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandcamp/openapi/bandcamp-merch-orders-api-openapi.yml
- filename: bandcamp-sales-api-openapi.yml
  format: yaml
  label: Bandcamp Sales API
  slug: bandcamp-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandcamp/openapi/bandcamp-sales-api-openapi.yml
- filename: bandcamp-oauth-api-openapi.yml
  format: yaml
  label: Bandcamp O Auth API
  slug: bandcamp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandcamp/openapi/bandcamp-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bandcamp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
hosts:
- cert_expires: Apr 27 21:10:22 2027 GMT
  host: bandcamp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bandcamp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bandcamp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bandcamp
provider_slug: bandcamp
slug: bandcamp-domain-security
source_filename: bandcamp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bandcamp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 21:10:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bandcamp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bandcamp/security/bandcamp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- Marketplace
- Indie
- Audio
- Sales
- Merch
---
