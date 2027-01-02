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
  domain: promtpress.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 20:15:45 2027 GMT
  host: promtpress.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 20:15:45 2027 GMT
  host: panel.promtpress.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PromtPress Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromtPress, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: PromtPress
provider_slug: promtpress-com
slug: promtpress-com-domain-security
source_filename: promtpress-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promtpress.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:15:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: panel.promtpress.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:15:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: promtpress.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promtpress-com/security/promtpress-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- Telegram
- Marketing
- Performance
- B2B
---
