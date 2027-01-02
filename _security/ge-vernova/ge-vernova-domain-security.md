---
api_specs:
- filename: ge-vernova-openapi-generated.yml
  format: yaml
  label: Proficy Historian REST API
  slug: ge-vernova-proficy-historian-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ge-vernova/openapi/_ae-authored/ge-vernova-openapi-generated.yml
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
  domain: gevernova.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 16:15:39 2027 GMT
  host: www.gevernova.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GE Vernova Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GE Vernova, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GE Vernova
provider_slug: ge-vernova
slug: ge-vernova-domain-security
source_filename: ge-vernova-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gevernova.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:15:39 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: gevernova.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ge-vernova/security/ge-vernova-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Decarbonization
- Electrification
- Energy
- Fortune 500
- Power
- Renewable Energy
- Sustainability
- Industrial
- Asset Performance Management
- Manufacturing Execution Systems
- Historian
- Grid
---
