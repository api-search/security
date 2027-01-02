---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: salesbot.cz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 11:27:57 2027 GMT
  host: salesbot.cz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 20:32:52 2027 GMT
  host: app.salesbot.cz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Salesbot.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesbot.cz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Salesbot.cz
provider_slug: salesbot-cz
slug: salesbot-cz-domain-security
source_filename: salesbot-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salesbot.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 11:27:57 2027 GMT\n  hsts: false\n- host: app.salesbot.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:32:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: salesbot.cz\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesbot-cz/security/salesbot-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- B2B
- Sales Automation
- Artificial Intelligence
- LinkedIn
- Czech Republic
- Platform
---
