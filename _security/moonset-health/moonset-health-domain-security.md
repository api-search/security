---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moonsethealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 20 13:27:45 2027 GMT
  host: www.moonsethealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moonset Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moonset Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Moonset Health
provider_slug: moonset-health
slug: moonset-health-domain-security
source_filename: moonset-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.moonsethealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 13:27:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: moonsethealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/moonset-health/security/moonset-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Documentation
- Home Care
- Hospice
- EHR Integration
---
