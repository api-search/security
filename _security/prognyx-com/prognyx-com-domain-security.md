---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prognyx.com
  spf: true
hosts:
- cert_expires: Jan 14 05:44:36 2027 GMT
  host: prognyx.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prognyx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prognyx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prognyx
provider_slug: prognyx-com
slug: prognyx-com-domain-security
source_filename: prognyx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prognyx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 05:44:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prognyx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prognyx-com/security/prognyx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Oncology
- Competitive Intelligence
- Pharma
- Biotechnology
- Data Analytics
---
