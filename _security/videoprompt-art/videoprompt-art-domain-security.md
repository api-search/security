---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: videoprompt.art
  spf: true
hosts:
- cert_expires: Feb 24 03:09:58 2027 GMT
  host: videoprompt.art
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Video Prompt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Video Prompt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Video Prompt
provider_slug: videoprompt-art
slug: videoprompt-art-domain-security
source_filename: videoprompt-art-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: videoprompt.art\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:09:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: videoprompt.art\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/videoprompt-art/security/videoprompt-art-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video
- Prompt
- Artificial Intelligence
- Content Creation
- Media
---
