---
api_specs:
- filename: siemens-alarms-api-openapi.yml
  format: yaml
  label: Siemens Alarms API
  slug: siemens-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens/openapi/siemens-alarms-api-openapi.yml
- filename: siemens-equipment-api-openapi.yml
  format: yaml
  label: Siemens Equipment API
  slug: siemens-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens/openapi/siemens-equipment-api-openapi.yml
- filename: siemens-points-api-openapi.yml
  format: yaml
  label: Siemens Points API
  slug: siemens-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens/openapi/siemens-points-api-openapi.yml
- filename: siemens-schedules-api-openapi.yml
  format: yaml
  label: Siemens Schedules API
  slug: siemens-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens/openapi/siemens-schedules-api-openapi.yml
- filename: siemens-trends-api-openapi.yml
  format: yaml
  label: Siemens Trends API
  slug: siemens-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens/openapi/siemens-trends-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: siemens.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: industrial-assets.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 28 09:09:30 2027 GMT
  host: www.siemens.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: developer.siemens.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: industrial-assets.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Siemens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siemens, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Siemens
provider_slug: siemens
slug: siemens-domain-security
source_filename: siemens-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.siemens.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 09:09:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.siemens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: industrial-assets.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: siemens.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n\
  \  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: industrial-assets.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siemens/security/siemens-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Automation
- Electrification
- Industry
- Manufacturing
- Building Automation
- Industrial IoT
- Smart Buildings
- Digital Twin
- Industrial
---
