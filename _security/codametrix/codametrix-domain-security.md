---
api_specs:
- filename: codametrix-components-api-openapi.yml
  format: yaml
  label: CodaMetrix Components API
  slug: codametrix-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codametrix/openapi/codametrix-components-api-openapi.yml
- filename: codametrix-incidents-api-openapi.yml
  format: yaml
  label: CodaMetrix Incidents API
  slug: codametrix-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codametrix/openapi/codametrix-incidents-api-openapi.yml
- filename: codametrix-scheduled-maintenances-api-openapi.yml
  format: yaml
  label: CodaMetrix Scheduled Maintenances API
  slug: codametrix-scheduled-maintenances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codametrix/openapi/codametrix-scheduled-maintenances-api-openapi.yml
- filename: codametrix-status-api-openapi.yml
  format: yaml
  label: CodaMetrix Status API
  slug: codametrix-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codametrix/openapi/codametrix-status-api-openapi.yml
- filename: codametrix-summary-api-openapi.yml
  format: yaml
  label: CodaMetrix Summary API
  slug: codametrix-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codametrix/openapi/codametrix-summary-api-openapi.yml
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
  domain: codametrix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - zendesk
hosts:
- cert_expires: Mar  7 00:18:10 2027 GMT
  host: www.codametrix.com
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
- cert_expires: Mar 13 06:22:31 2027 GMT
  host: status.codametrix.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CodaMetrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodaMetrix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CodaMetrix
provider_slug: codametrix
slug: codametrix-domain-security
source_filename: codametrix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.codametrix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:18:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: status.codametrix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: codametrix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - zendesk\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codametrix/security/codametrix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health Systems
- Medical Coding
- Autonomous Coding
- Revenue Cycle Management
- Clinical Documentation
- Healthcare AI
- Machine Learning
- Natural Language Processing
- EHR Integration
- Status
---
