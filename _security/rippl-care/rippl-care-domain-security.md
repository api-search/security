---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ripplcare.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 20:39:46 2027 GMT
  host: www.ripplcare.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 10:44:45 2027 GMT
  host: ripplcare.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rippl Care * Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rippl Care *, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Rippl Care *
provider_slug: rippl-care
slug: rippl-care-domain-security
source_filename: rippl-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ripplcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: ripplcare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:44:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ripplcare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rippl-care/security/rippl-care-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Life Sciences
- Healthcare
- Behavioral Health
- Dementia Care
- Senior Care
- Value-Based Care
- Telehealth
---
