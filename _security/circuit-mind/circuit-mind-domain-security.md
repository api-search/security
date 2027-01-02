---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: circuitmind.io
  spf: true
hosts:
- cert_expires: Feb  2 11:12:45 2027 GMT
  host: circuitmind.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Circuit Mind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circuit Mind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Circuit Mind
provider_slug: circuit-mind
slug: circuit-mind-domain-security
source_filename: circuit-mind-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: circuitmind.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:12:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: circuitmind.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/circuit-mind/security/circuit-mind-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Electronics Design
- Verification
- Hardware
---
