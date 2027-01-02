---
api_specs:
- filename: peakcam-io-ask-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Ask API
  slug: peakcam-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-ask-api-openapi.yml
- filename: peakcam-io-batch-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Batch API
  slug: peakcam-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-batch-api-openapi.yml
- filename: peakcam-io-cams-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Cams API
  slug: peakcam-io-cams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-cams-api-openapi.yml
- filename: peakcam-io-forecast-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Forecast API
  slug: peakcam-io-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-forecast-api-openapi.yml
- filename: peakcam-io-history-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts History API
  slug: peakcam-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-history-api-openapi.yml
- filename: peakcam-io-leaderboards-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Leaderboards API
  slug: peakcam-io-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-leaderboards-api-openapi.yml
- filename: peakcam-io-powder-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Powder API
  slug: peakcam-io-powder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-powder-api-openapi.yml
- filename: peakcam-io-resorts-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Resorts API
  slug: peakcam-io-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-resorts-api-openapi.yml
- filename: peakcam-io-score-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Score API
  slug: peakcam-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-score-api-openapi.yml
- filename: peakcam-io-status-api-openapi.yml
  format: yaml
  label: Peak Cam Resorts Status API
  slug: peakcam-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peakcam-io/openapi/peakcam-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peakcam.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 22:00:02 2027 GMT
  host: www.peakcam.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peak Cam Resorts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peak Cam Resorts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Peak Cam Resorts
provider_slug: peakcam-io
slug: peakcam-io-domain-security
source_filename: peakcam-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.peakcam.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:00:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peakcam.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peakcam-io/security/peakcam-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ski
- Webcams
- Snow Report
- Weather
- Outdoors
---
