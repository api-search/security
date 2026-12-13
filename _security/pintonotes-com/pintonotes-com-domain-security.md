---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pintonotes.com
  spf: false
hosts:
- cert_expires: Jan  6 14:56:13 2027 GMT
  host: pintonotes.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pinto Notes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinto Notes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Pinto Notes
provider_slug: pintonotes-com
slug: pintonotes-com-domain-security
source_filename: pintonotes-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pintonotes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 14:56:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pintonotes.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pintonotes-com/security/pintonotes-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Note Taking
- AI Integration
- Productivity
- Privacy
- Cross-Platform
---
