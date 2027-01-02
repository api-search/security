---
api_specs:
- filename: siemens-mindsphere-aspect-types-api-openapi.yml
  format: yaml
  label: Siemens MindSphere Aspect Types API
  slug: siemens-mindsphere-aspect-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens-mindsphere/openapi/siemens-mindsphere-aspect-types-api-openapi.yml
- filename: siemens-mindsphere-asset-types-api-openapi.yml
  format: yaml
  label: Siemens MindSphere Asset Types API
  slug: siemens-mindsphere-asset-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens-mindsphere/openapi/siemens-mindsphere-asset-types-api-openapi.yml
- filename: siemens-mindsphere-assets-api-openapi.yml
  format: yaml
  label: Siemens MindSphere Assets API
  slug: siemens-mindsphere-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens-mindsphere/openapi/siemens-mindsphere-assets-api-openapi.yml
- filename: siemens-mindsphere-time-series-api-openapi.yml
  format: yaml
  label: Siemens Insights Hub (MindSphere) Time Series API
  slug: siemens-mindsphere-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siemens-mindsphere/openapi/siemens-mindsphere-time-series-api-openapi.yml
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
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mindsphere.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
  - microsoft
hosts:
- cert_expires: Jun 28 12:51:32 2027 GMT
  host: siemens.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: documentation.mindsphere.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Siemens Insights Hub (MindSphere) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siemens Insights Hub (MindSphere), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Siemens Insights Hub (MindSphere)
provider_slug: siemens-mindsphere
slug: siemens-mindsphere-domain-security
source_filename: siemens-mindsphere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siemens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 12:51:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.mindsphere.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.siemens.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: siemens.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  -\
  \ openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mindsphere.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/siemens-mindsphere/security/siemens-mindsphere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- IoT
- Industrial
- Digital Twin
- Time Series
- Asset Management
- Industrial IoT
- Insights Hub
---
