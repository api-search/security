---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com;"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infogram.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 25 01:09:21 2027 GMT
  host: infogram.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 25 01:09:21 2027 GMT
  host: api.infogram.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Infogram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infogram, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infogram
provider_slug: infogram
slug: infogram-domain-security
source_filename: infogram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infogram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 25 01:09:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.infogram.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 25 01:09:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: infogram.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com;\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infogram/security/infogram-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Data Visualization
- Infographics
- Charts
- Dashboards
- Reporting
- Business Intelligence
- Content
- Embed
---
