---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: onegtmlab.dev
  spf: true
hosts:
- cert_expires: Jan 22 20:40:30 2027 GMT
  host: www.onegtmlab.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ONEGTMLAB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ONEGTMLAB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ONEGTMLAB
provider_slug: onegtmlab-dev
slug: onegtmlab-dev-domain-security
source_filename: onegtmlab-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onegtmlab.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 20:40:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: onegtmlab.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onegtmlab-dev/security/onegtmlab-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Go-To-Market
- Marketing
- B2B
- Software-as-a-Service
---
