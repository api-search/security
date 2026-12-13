---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: wave-ai.net
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lyricstudio.net
  spf: true
hosts:
- cert_expires: Jan 18 09:13:00 2027 GMT
  host: wave-ai.net
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 00:30:27 2027 GMT
  host: lyricstudio.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 08:03:47 2027 GMT
  host: melodystudio.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wave AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wave AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wave AI
provider_slug: wave-ai
slug: wave-ai-domain-security
source_filename: wave-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wave-ai.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 09:13:00 2027 GMT\n  hsts: false\n- host: lyricstudio.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:30:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: melodystudio.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 08:03:47 2027 GMT\n  hsts: false\ndomains:\n- domain: wave-ai.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: lyricstudio.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wave-ai/security/wave-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Music
- Generative AI
- Songwriting
- Creativity
- Machine Learning
- Consumer SaaS
---
