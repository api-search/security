---
api_specs:
- filename: transistor-account-api-openapi.yml
  format: yaml
  label: Transistor Account API
  slug: transistor-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-account-api-openapi.yml
- filename: transistor-analytics-api-openapi.yml
  format: yaml
  label: Transistor Analytics API
  slug: transistor-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-analytics-api-openapi.yml
- filename: transistor-episodes-api-openapi.yml
  format: yaml
  label: Transistor Episodes API
  slug: transistor-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-episodes-api-openapi.yml
- filename: transistor-shows-api-openapi.yml
  format: yaml
  label: Transistor Shows API
  slug: transistor-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-shows-api-openapi.yml
- filename: transistor-subscribers-api-openapi.yml
  format: yaml
  label: Transistor Subscribers API
  slug: transistor-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-subscribers-api-openapi.yml
- filename: transistor-webhooks-api-openapi.yml
  format: yaml
  label: Transistor Webhooks API
  slug: transistor-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transistor/openapi/transistor-webhooks-api-openapi.yml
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
  domain: transistor.fm
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Jan 31 13:33:50 2027 GMT
  host: transistor.fm
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 09:58:59 2027 GMT
  host: developers.transistor.fm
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
- cert_expires: Jan 19 12:27:15 2027 GMT
  host: api.transistor.fm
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Transistor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transistor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Transistor
provider_slug: transistor
slug: transistor-domain-security
source_filename: transistor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transistor.fm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:33:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.transistor.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 09:58:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.transistor.fm\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 12:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: transistor.fm\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transistor/security/transistor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Podcasts
- Podcast Hosting
- Analytics
- Media
- Audio
- JSON:API
---
