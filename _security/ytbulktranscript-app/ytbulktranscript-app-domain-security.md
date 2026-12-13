---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: ytbulktranscript.app
  spf: true
hosts:
- cert_expires: Jan  7 02:28:48 2027 GMT
  host: ytbulktranscript.app
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YouTube Bulk Transcript Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YouTube Bulk Transcript, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: YouTube Bulk Transcript
provider_slug: ytbulktranscript-app
slug: ytbulktranscript-app-domain-security
source_filename: ytbulktranscript-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ytbulktranscript.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 02:28:48 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ytbulktranscript.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ytbulktranscript-app/security/ytbulktranscript-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transcripts
- YouTube
- Bulk
- Pay-per-use
---
