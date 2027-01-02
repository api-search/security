---
api_specs:
- filename: otonomo-eu-api-openapi.yml
  format: yaml
  label: Otonomo EU API
  slug: otonomo-eu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/otonomo/openapi/otonomo-eu-api-openapi.yml
- filename: otonomo-us-api-openapi.yml
  format: yaml
  label: Otonomo US API
  slug: otonomo-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/otonomo/openapi/otonomo-us-api-openapi.yml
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
  domain: otonomo.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
hosts:
- host: otonomo.io
  https: false
  https_record:
    present: false
- cert_expires: Jan 28 19:55:54 2027 GMT
  host: docs.otonomo.io
  hsts: null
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
- cert_expires: Mar  3 15:23:59 2027 GMT
  host: api.otonomo.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Otonomo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Otonomo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Otonomo
provider_slug: otonomo
slug: otonomo-domain-security
source_filename: otonomo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: otonomo.io\n  https_record:\n    present: false\n  https: false\n- host: docs.otonomo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:55:54 2027 GMT\n  hsts: null\n- host: api.otonomo.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  3 15:23:59 2027 GMT\n  hsts: null\ndomains:\n- domain: otonomo.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/otonomo/security/otonomo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Connected Vehicles
- Automotive
- Fleet Management
- Telematics
- Vehicle Data
- Mobility
- IoT
- Location
---
