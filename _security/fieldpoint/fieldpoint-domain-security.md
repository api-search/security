---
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
  domain: fieldpoint.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 14 22:25:36 2027 GMT
  host: fieldpoint.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.fieldpoint.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fieldpoint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fieldpoint, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fieldpoint
provider_slug: fieldpoint
slug: fieldpoint-domain-security
source_filename: fieldpoint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fieldpoint.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 22:25:36 2027 GMT\n  hsts: false\n- host: api.fieldpoint.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fieldpoint.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fieldpoint/security/fieldpoint-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Field Service Management
- Work Orders
- Scheduling
- Dispatching
- Technician Management
- Asset Tracking
- Service Contracts
- Mobile Workforce
- Inventory
- Enterprise Software
---
