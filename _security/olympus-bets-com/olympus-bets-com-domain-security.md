---
api_specs:
- filename: olympus-bets-com-best-bets-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Best Bets API
  slug: olympus-bets-com-best-bets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-best-bets-api-openapi.yml
- filename: olympus-bets-com-esports-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Esports API
  slug: olympus-bets-com-esports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-esports-api-openapi.yml
- filename: olympus-bets-com-performance-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Performance API
  slug: olympus-bets-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-performance-api-openapi.yml
- filename: olympus-bets-com-players-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Players API
  slug: olympus-bets-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-players-api-openapi.yml
- filename: olympus-bets-com-projections-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Projections API
  slug: olympus-bets-com-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-projections-api-openapi.yml
- filename: olympus-bets-com-schedules-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Schedules API
  slug: olympus-bets-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-schedules-api-openapi.yml
- filename: olympus-bets-com-teams-api-openapi.yml
  format: yaml
  label: Olympus Bets LLC Teams API
  slug: olympus-bets-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olympus-bets-com/openapi/olympus-bets-com-teams-api-openapi.yml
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
  domain: olympus-bets.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 19:24:48 2027 GMT
  host: olympus-bets.com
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
- cert_expires: Mar  2 19:24:48 2027 GMT
  host: app.olympus-bets.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Olympus Bets LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Olympus Bets LLC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Olympus Bets LLC
provider_slug: olympus-bets-com
slug: olympus-bets-com-domain-security
source_filename: olympus-bets-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: olympus-bets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:24:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.olympus-bets.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 19:24:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: olympus-bets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/olympus-bets-com/security/olympus-bets-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sports Analytics
- Data
- Research
- Analytics
- Gaming
---
