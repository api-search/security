---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: autoclip.sh
  spf: true
hosts:
- cert_expires: Feb 23 08:03:23 2027 GMT
  host: autoclip.sh
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoClip.sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoClip.sh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AutoClip.sh
provider_slug: autoclip-sh
slug: autoclip-sh-domain-security
source_filename: autoclip-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autoclip.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 08:03:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: autoclip.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autoclip-sh/security/autoclip-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Transcription
- Clipping
- Artificial Intelligence
---
