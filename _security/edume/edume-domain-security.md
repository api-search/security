---
api_specs:
- filename: edume-contents-api-openapi.yml
  format: yaml
  label: EduMe Contents API
  slug: edume-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-contents-api-openapi.yml
- filename: edume-groups-and-teams-api-openapi.yml
  format: yaml
  label: EduMe Groups and Teams API
  slug: edume-groups-and-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-groups-and-teams-api-openapi.yml
- filename: edume-seamless-links-api-openapi.yml
  format: yaml
  label: EduMe Seamless Links API
  slug: edume-seamless-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-seamless-links-api-openapi.yml
- filename: edume-stats-api-openapi.yml
  format: yaml
  label: EduMe Stats API
  slug: edume-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-stats-api-openapi.yml
- filename: edume-status-api-openapi.yml
  format: yaml
  label: EduMe Status API
  slug: edume-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-status-api-openapi.yml
- filename: edume-tags-api-openapi.yml
  format: yaml
  label: EduMe Tags API
  slug: edume-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-tags-api-openapi.yml
- filename: edume-users-api-openapi.yml
  format: yaml
  label: EduMe Users API
  slug: edume-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-users-api-openapi.yml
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
  domain: edume.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 24 07:29:03 2027 GMT
  host: www.edume.com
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
- cert_expires: Feb 14 00:54:18 2027 GMT
  host: developers.edume.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 05:27:10 2027 GMT
  host: api.edume.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EduMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EduMe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EduMe
provider_slug: edume
slug: edume-domain-security
source_filename: edume-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.edume.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:29:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.edume.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:54:18 2027 GMT\n  hsts: false\n- host: api.edume.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:27:10 2027 GMT\n  hsts: null\ndomains:\n- domain: edume.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edume/security/edume-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Learning
- Mobile
- Training
- Workforce
---
