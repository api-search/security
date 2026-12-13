---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: session-replay.com
  spf: true
hosts:
- cert_expires: Feb 19 12:37:57 2027 GMT
  host: session-replay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Session Replay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Session Replay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Session Replay
provider_slug: session-replay-com
slug: session-replay-com-domain-security
source_filename: session-replay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: session-replay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 12:37:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: session-replay.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/session-replay-com/security/session-replay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Bug Reporting
- QA
- Developer Tools
- Chrome Extension
---
