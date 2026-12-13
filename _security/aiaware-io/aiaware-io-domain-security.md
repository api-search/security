---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: aiaware.io
  spf: true
hosts:
- cert_expires: Feb  3 22:55:17 2027 GMT
  host: aiaware.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Aware Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Aware, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AI Aware
provider_slug: aiaware-io
slug: aiaware-io-domain-security
source_filename: aiaware-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiaware.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 22:55:17 2027 GMT\n  hsts: false\ndomains:\n- domain: aiaware.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiaware-io/security/aiaware-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Detection
- Text Detection
- Image Detection
- Deepfake Detection
- Audio Detection
- Cybersecurity
- Financial Services
- Legal
---
