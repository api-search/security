---
api_specs:
- filename: synchroteam-openapi-generated.yml
  format: yaml
  label: Synchroteam API
  slug: synchroteam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synchroteam/openapi/_ae-authored/synchroteam-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: synchroteam.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 20 01:18:53 2027 GMT
  host: www.synchroteam.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Synchroteam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Synchroteam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Synchroteam
provider_slug: synchroteam
slug: synchroteam-domain-security
source_filename: synchroteam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synchroteam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 01:18:53 2027 GMT\n  hsts: false\ndomains:\n- domain: synchroteam.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synchroteam/security/synchroteam-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Field Service Management
- Workforce Management
- Route Optimization
- CRM
- Inventory
- Scheduling
- Mobile App
---
