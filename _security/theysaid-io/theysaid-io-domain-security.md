---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: theysaid.io
  spf: true
hosts:
- cert_expires: Feb  9 14:13:00 2027 GMT
  host: theysaid.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheySaid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheySaid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TheySaid
provider_slug: theysaid-io
slug: theysaid-io-domain-security
source_filename: theysaid-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theysaid.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:13:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: theysaid.io\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theysaid-io/security/theysaid-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- User Testing
- Synthetic Testers
- Product Design
- Feedback
---
