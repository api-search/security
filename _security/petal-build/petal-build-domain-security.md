---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: petal.build
  spf: true
hosts:
- cert_expires: Feb  7 11:38:22 2027 GMT
  host: petal.build
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: petal-build Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for petal-build, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: petal-build
provider_slug: petal-build
slug: petal-build-domain-security
source_filename: petal-build-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: petal.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 11:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: petal.build\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/petal-build/security/petal-build-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- UI Components
- Phoenix Framework
- Design Systems
- Developer Tools
- Open Source
---
