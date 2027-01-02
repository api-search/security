---
api_specs:
- filename: utilita-components-api-openapi.yml
  format: yaml
  label: Utilita Components API
  slug: utilita-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-components-api-openapi.yml
- filename: utilita-incidents-api-openapi.yml
  format: yaml
  label: Utilita Incidents API
  slug: utilita-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-incidents-api-openapi.yml
- filename: utilita-scheduled-maintenance-api-openapi.yml
  format: yaml
  label: Utilita Scheduled Maintenance API
  slug: utilita-scheduled-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-scheduled-maintenance-api-openapi.yml
- filename: utilita-status-api-openapi.yml
  format: yaml
  label: Utilita Status API
  slug: utilita-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-status-api-openapi.yml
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
  domain: utilita.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Mar 15 00:47:20 2027 GMT
  host: utilita.co.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 12:22:28 2027 GMT
  host: status.utilita.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Utilita Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Utilita, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Utilita
provider_slug: utilita
slug: utilita-domain-security
source_filename: utilita-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: utilita.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 00:47:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: status.utilita.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 12:22:28 2027 GMT\n  hsts: null\ndomains:\n- domain: utilita.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/utilita/security/utilita-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- United Kingdom
- Utilities
- Electricity
- Gas
- Smart Metering
- Prepayment
- Energy Retail
- Status
- Operational Transparency
---
