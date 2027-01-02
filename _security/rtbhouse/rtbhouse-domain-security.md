---
api_specs:
- filename: rtbhouse-advertisers-api-openapi.yml
  format: yaml
  label: RTB House Advertisers API
  slug: rtbhouse-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtbhouse/openapi/rtbhouse-advertisers-api-openapi.yml
- filename: rtbhouse-dev-api-openapi.yml
  format: yaml
  label: RTB House Dev API
  slug: rtbhouse-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtbhouse/openapi/rtbhouse-dev-api-openapi.yml
- filename: rtbhouse-statistics-api-openapi.yml
  format: yaml
  label: RTB House Statistics API
  slug: rtbhouse-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtbhouse/openapi/rtbhouse-statistics-api-openapi.yml
- filename: rtbhouse-tokens-api-openapi.yml
  format: yaml
  label: RTB House Tokens API
  slug: rtbhouse-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtbhouse/openapi/rtbhouse-tokens-api-openapi.yml
- filename: rtbhouse-user-api-openapi.yml
  format: yaml
  label: RTB House User API
  slug: rtbhouse-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rtbhouse/openapi/rtbhouse-user-api-openapi.yml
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
  domain: rtbhouse.com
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
  - microsoft
  - slack
hosts:
- cert_expires: Mar  8 15:45:20 2027 GMT
  host: www.rtbhouse.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 04:20:43 2027 GMT
  host: api.panel.rtbhouse.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RTB House Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTB House, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RTB House
provider_slug: rtbhouse
slug: rtbhouse-domain-security
source_filename: rtbhouse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rtbhouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 15:45:20 2027 GMT\n  hsts: false\n- host: api.panel.rtbhouse.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:20:43 2027 GMT\n  hsts: null\ndomains:\n- domain: rtbhouse.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rtbhouse/security/rtbhouse-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Retargeting
- Programmatic
- DSP
- Deep Learning
- RTB
- Performance Marketing
---
