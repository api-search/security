---
api_specs:
- filename: shortgenius-com-audio-api-openapi.yml
  format: yaml
  label: ShortGenius Audio API
  slug: shortgenius-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-audio-api-openapi.yml
- filename: shortgenius-com-connections-api-openapi.yml
  format: yaml
  label: ShortGenius Connections API
  slug: shortgenius-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-connections-api-openapi.yml
- filename: shortgenius-com-credits-api-openapi.yml
  format: yaml
  label: ShortGenius Credits API
  slug: shortgenius-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-credits-api-openapi.yml
- filename: shortgenius-com-health-api-openapi.yml
  format: yaml
  label: ShortGenius Health API
  slug: shortgenius-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-health-api-openapi.yml
- filename: shortgenius-com-images-api-openapi.yml
  format: yaml
  label: ShortGenius Images API
  slug: shortgenius-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-images-api-openapi.yml
- filename: shortgenius-com-music-api-openapi.yml
  format: yaml
  label: ShortGenius Music API
  slug: shortgenius-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-music-api-openapi.yml
- filename: shortgenius-com-series-api-openapi.yml
  format: yaml
  label: ShortGenius Series API
  slug: shortgenius-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-series-api-openapi.yml
- filename: shortgenius-com-videos-api-openapi.yml
  format: yaml
  label: ShortGenius Videos API
  slug: shortgenius-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-videos-api-openapi.yml
- filename: shortgenius-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: ShortGenius Webhook Endpoints API
  slug: shortgenius-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortgenius-com/openapi/shortgenius-com-webhook-endpoints-api-openapi.yml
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
  domain: shortgenius.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - openai
  - stripe
hosts:
- cert_expires: Mar  5 15:18:50 2027 GMT
  host: shortgenius.com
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
- cert_expires: Mar  5 15:18:50 2027 GMT
  host: app.shortgenius.com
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
- cert_expires: Mar  5 15:18:50 2027 GMT
  host: api.shortgenius.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ShortGenius Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ShortGenius, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ShortGenius
provider_slug: shortgenius-com
slug: shortgenius-com-domain-security
source_filename: shortgenius-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shortgenius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.shortgenius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shortgenius.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:18:50 2027 GMT\n  hsts: null\ndomains:\n- domain: shortgenius.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shortgenius-com/security/shortgenius-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Advertising
- Social Media
- Automation
---
