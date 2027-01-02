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
  dnssec: true
  dnssec_validated: true
  domain: sdworx.com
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
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jun 11 11:02:29 2027 GMT
  host: www.sdworx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SD Worx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SD Worx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SD Worx
provider_slug: sd-worx
slug: sd-worx-domain-security
source_filename: sd-worx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sdworx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 11:02:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sdworx.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sd-worx/security/sd-worx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Human Resources
- Payroll
- Workforce Management
- Europe
- Cloud
---
