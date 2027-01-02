---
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
  domain: manpowergroup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - apple
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 16:31:01 2027 GMT
  host: www.manpowergroup.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ManpowerGroup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ManpowerGroup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ManpowerGroup
provider_slug: manpowergroup
slug: manpowergroup-domain-security
source_filename: manpowergroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.manpowergroup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 25 16:31:01 2027 GMT\n  hsts: false\ndomains:\n- domain: manpowergroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - apple\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manpowergroup/security/manpowergroup-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Workforce
- Staffing
- Talent
- Human Resources
- Fortune 500
---
