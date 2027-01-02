---
api_specs:
- filename: near-space-labs-tile-api-openapi.yml
  format: yaml
  label: Near Space Labs Tile API
  slug: near-space-labs-tile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/near-space-labs/openapi/near-space-labs-tile-api-openapi.yml
- filename: near-space-labs-oauth-api-openapi.yml
  format: yaml
  label: Near Space Labs OAUTH API
  slug: near-space-labs-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/near-space-labs/openapi/near-space-labs-oauth-api-openapi.yml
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
  domain: nearspacelabs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nearspacelabs.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 17:28:35 2027 GMT
  host: www.nearspacelabs.com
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
- cert_expires: Jan 20 14:22:10 2027 GMT
  host: docs.nearspacelabs.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:32:11 2027 GMT
  host: api.nearspacelabs.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Near Space Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Near Space Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Near Space Labs
provider_slug: near-space-labs
slug: near-space-labs-domain-security
source_filename: near-space-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nearspacelabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 17:28:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nearspacelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:22:10 2027 GMT\n  hsts: false\n- host: api.nearspacelabs.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:32:11 2027 GMT\n  hsts: null\ndomains:\n- domain: nearspacelabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nearspacelabs.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/near-space-labs/security/near-space-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Earth Observation
- Aerial Imagery
- Geospatial
- Satellite and Remote Sensing
- Mapping
- Tiles
- Insurance
- Government
- Utilities
- Location
- Imagery
- Remote Sensing
---
