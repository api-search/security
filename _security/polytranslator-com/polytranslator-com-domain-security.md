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
  domain: polytranslator.com
  spf: true
hosts:
- cert_expires: Jan 22 05:25:25 2027 GMT
  host: polytranslator.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Polytranslator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polytranslator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Polytranslator
provider_slug: polytranslator-com
slug: polytranslator-com-domain-security
source_filename: polytranslator-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polytranslator.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:25:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: polytranslator.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polytranslator-com/security/polytranslator-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Translation
- Free
- No Sign Up
---
