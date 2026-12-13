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
  domain: previewsend.com
  spf: false
hosts:
- cert_expires: Feb 15 11:56:12 2027 GMT
  host: previewsend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PreviewSend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PreviewSend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: PreviewSend
provider_slug: previewsend-com
slug: previewsend-com-domain-security
source_filename: previewsend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: previewsend.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:56:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: previewsend.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/previewsend-com/security/previewsend-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Web Development
- Artificial Intelligence
- Site Preview
- Collaboration
---
