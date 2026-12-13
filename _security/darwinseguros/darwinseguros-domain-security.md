---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: true
  domain: darwinseguros.com
  spf: true
hosts:
- cert_expires: Jan 16 00:12:50 2027 GMT
  host: www.darwinseguros.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Darwinseguros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Darwinseguros, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Darwinseguros
provider_slug: darwinseguros
slug: darwinseguros-domain-security
source_filename: darwinseguros-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.darwinseguros.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 00:12:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: darwinseguros.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/darwinseguros/security/darwinseguros-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Insurance
- Brazil
- Auto Insurance
- Business Insurance
- Broker Portal
---
