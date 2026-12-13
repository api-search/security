---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pixolm.com
  spf: true
hosts:
- cert_expires: Jan 11 10:26:08 2027 GMT
  host: pixolm.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pixolm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pixolm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pixolm
provider_slug: pixolm-com
slug: pixolm-com-domain-security
source_filename: pixolm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pixolm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 10:26:08 2027 GMT\n  hsts: false\ndomains:\n- domain: pixolm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pixolm-com/security/pixolm-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Image Generation
- Editing
- Software-as-a-Service
---
