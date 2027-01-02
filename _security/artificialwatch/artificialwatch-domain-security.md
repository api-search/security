---
api_specs:
- filename: artificialwatch-cutoffs-api-openapi.yml
  format: yaml
  label: ArtificialWatch Cutoffs API
  slug: artificialwatch-cutoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-cutoffs-api-openapi.yml
- filename: artificialwatch-leaderboards-api-openapi.yml
  format: yaml
  label: ArtificialWatch Leaderboards API
  slug: artificialwatch-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-leaderboards-api-openapi.yml
- filename: artificialwatch-open-weights-api-openapi.yml
  format: yaml
  label: ArtificialWatch Open Weights API
  slug: artificialwatch-open-weights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-open-weights-api-openapi.yml
- filename: artificialwatch-prices-api-openapi.yml
  format: yaml
  label: ArtificialWatch Prices API
  slug: artificialwatch-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-prices-api-openapi.yml
- filename: artificialwatch-releases-api-openapi.yml
  format: yaml
  label: ArtificialWatch Releases API
  slug: artificialwatch-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-releases-api-openapi.yml
- filename: artificialwatch-retirements-api-openapi.yml
  format: yaml
  label: ArtificialWatch Retirements API
  slug: artificialwatch-retirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-retirements-api-openapi.yml
- filename: artificialwatch-stealth-api-openapi.yml
  format: yaml
  label: ArtificialWatch Stealth API
  slug: artificialwatch-stealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artificialwatch/openapi/artificialwatch-stealth-api-openapi.yml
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
  domain: artificialwatch.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb  1 18:40:48 2027 GMT
  host: artificialwatch.com
  hsts: true
  hsts_max_age: 63072000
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
name: ArtificialWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ArtificialWatch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ArtificialWatch
provider_slug: artificialwatch
slug: artificialwatch-domain-security
source_filename: artificialwatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artificialwatch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:40:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: artificialwatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artificialwatch/security/artificialwatch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI MODEL DATA
- Leaderboards
- Benchmarks
- RSS feed
- Open Data
---
