---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: signaldaemon.com
  spf: true
hosts:
- cert_expires: Dec 30 12:28:04 2026 GMT
  host: signaldaemon.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: signaldaemon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for signaldaemon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: signaldaemon
provider_slug: signaldaemon-com
slug: signaldaemon-com-domain-security
source_filename: signaldaemon-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signaldaemon.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 12:28:04 2026 GMT\n  hsts: false\ndomains:\n- domain: signaldaemon.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signaldaemon-com/security/signaldaemon-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Signal Intelligence
- AI Agents
- Cryptocurrency
---
