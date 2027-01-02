---
api_specs:
- filename: clearmarket-fyi-catalysts-api-openapi.yml
  format: yaml
  label: ClearMarket Catalysts API
  slug: clearmarket-fyi-catalysts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-catalysts-api-openapi.yml
- filename: clearmarket-fyi-clearmarket-api-api-openapi.yml
  format: yaml
  label: ClearMarket ClearMarket API
  slug: clearmarket-fyi-clearmarket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-clearmarket-api-api-openapi.yml
- filename: clearmarket-fyi-events-api-openapi.yml
  format: yaml
  label: ClearMarket Events API
  slug: clearmarket-fyi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-events-api-openapi.yml
- filename: clearmarket-fyi-keys-api-openapi.yml
  format: yaml
  label: ClearMarket Keys API
  slug: clearmarket-fyi-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-keys-api-openapi.yml
- filename: clearmarket-fyi-markets-api-openapi.yml
  format: yaml
  label: ClearMarket Markets API
  slug: clearmarket-fyi-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-markets-api-openapi.yml
- filename: clearmarket-fyi-marks-api-openapi.yml
  format: yaml
  label: ClearMarket Marks API
  slug: clearmarket-fyi-marks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-marks-api-openapi.yml
- filename: clearmarket-fyi-signals-api-openapi.yml
  format: yaml
  label: ClearMarket Signals API
  slug: clearmarket-fyi-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-signals-api-openapi.yml
- filename: clearmarket-fyi-spot-api-openapi.yml
  format: yaml
  label: ClearMarket Spot API
  slug: clearmarket-fyi-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-spot-api-openapi.yml
- filename: clearmarket-fyi-status-api-openapi.yml
  format: yaml
  label: ClearMarket Status API
  slug: clearmarket-fyi-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearmarket-fyi/openapi/clearmarket-fyi-status-api-openapi.yml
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
  domain: clearmarket.fyi
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 16:32:28 2027 GMT
  host: clearmarket.fyi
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
- cert_expires: Feb 25 18:50:25 2027 GMT
  host: api.clearmarket.fyi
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ClearMarket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClearMarket, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ClearMarket
provider_slug: clearmarket-fyi
slug: clearmarket-fyi-domain-security
source_filename: clearmarket-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearmarket.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 16:32:28 2027 GMT\n  hsts: false\n- host: api.clearmarket.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 18:50:25 2027 GMT\n  hsts: false\ndomains:\n- domain: clearmarket.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearmarket-fyi/security/clearmarket-fyi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Prediction Markets
- Market Data API
- Signal Feed
- Daily Wire
- Market Intelligence
---
