---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: poolproof.ru
  spf: true
hosts:
- cert_expires: Jan 16 14:26:39 2027 GMT
  host: poolproof.ru
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: poolproof-ru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for poolproof-ru, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: poolproof-ru
provider_slug: poolproof-ru
slug: poolproof-ru-domain-security
source_filename: poolproof-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poolproof.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 14:26:39 2027 GMT\n  hsts: null\ndomains:\n- domain: poolproof.ru\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poolproof-ru/security/poolproof-ru-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
---
