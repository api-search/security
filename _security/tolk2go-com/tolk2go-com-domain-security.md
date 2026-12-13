---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tolk2go.com
  spf: true
hosts:
- cert_expires: Jan 22 01:37:27 2027 GMT
  host: tolk2go.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tolk2Go Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tolk2Go, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Tolk2Go
provider_slug: tolk2go-com
slug: tolk2go-com-domain-security
source_filename: tolk2go-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tolk2go.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 01:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tolk2go.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tolk2go-com/security/tolk2go-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Interpreter
- Booking
- Europe
- Language
---
