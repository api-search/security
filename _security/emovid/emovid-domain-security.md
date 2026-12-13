---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: emovid.com
  spf: true
hosts:
- cert_expires: Jan  4 01:40:44 2027 GMT
  host: www.emovid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Emovid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Emovid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Emovid
provider_slug: emovid
slug: emovid-domain-security
source_filename: emovid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emovid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 01:40:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emovid.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emovid/security/emovid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Video Messaging
- Asynchronous Communication
- Enterprise
- Security
- Integration
---
