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
  domain: capstoneenergyplus.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 09:01:49 2027 GMT
  host: www.capstoneenergyplus.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Capstone Turbine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capstone Turbine, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Capstone Turbine
provider_slug: capstone-turbine
slug: capstone-turbine-domain-security
source_filename: capstone-turbine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capstoneenergyplus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:01:49 2027 GMT\n  hsts: null\ndomains:\n- domain: capstoneenergyplus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capstone-turbine/security/capstone-turbine-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Microturbines
- Clean Energy
- Power Generation
- Microgrid
- Combined Heat and Power
- Manufacturing
---
