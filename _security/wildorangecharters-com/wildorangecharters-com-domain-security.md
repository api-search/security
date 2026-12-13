---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h2
      - http/1.1
      target: wildorangecharters.com
    published: true
  dnssec: true
  domain: wildorangecharters.com
  spf: false
hosts:
- cert_expires: Jan  4 01:43:05 2027 GMT
  host: wildorangecharters.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wild Orange Charters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wild Orange Charters, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Wild Orange Charters
provider_slug: wildorangecharters-com
slug: wildorangecharters-com-domain-security
source_filename: wildorangecharters-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wildorangecharters.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 01:43:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wildorangecharters.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: wildorangecharters.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/wildorangecharters-com/security/wildorangecharters-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fishing
- Charter
- Family
- Gulf
- Alabama
---
