---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: ferbu.no
  spf: true
hosts:
- cert_expires: Jan  4 14:53:52 2027 GMT
  host: ferbu.no
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Klinikk Ferbu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klinikk Ferbu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Klinikk Ferbu
provider_slug: ferbu-no
slug: ferbu-no-domain-security
source_filename: ferbu-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ferbu.no\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 14:53:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ferbu.no\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/ferbu-no/security/ferbu-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Hair Transplant
- Norway
- Clinics
---
