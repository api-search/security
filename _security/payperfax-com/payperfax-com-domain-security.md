---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: payperfax.com
  spf: true
hosts:
- cert_expires: Jan 13 17:34:18 2027 GMT
  host: payperfax.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayPerFax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayPerFax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PayPerFax
provider_slug: payperfax-com
slug: payperfax-com-domain-security
source_filename: payperfax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payperfax.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 17:34:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: payperfax.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/payperfax-com/security/payperfax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Online Fax
- Pay-per-use
- Business Services
- International Fax
---
