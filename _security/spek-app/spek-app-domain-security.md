---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: spek.app
  spf: true
hosts:
- cert_expires: Feb 15 11:08:13 2027 GMT
  host: spek.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spek
provider_slug: spek-app
slug: spek-app-domain-security
source_filename: spek-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spek.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 11:08:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spek.app\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spek-app/security/spek-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- App Store Optimization
- ASO
- Mobile App
- Keyword Research
- MCP
- App Store
- Google Play
---
