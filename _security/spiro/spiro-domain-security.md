---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: spiro.bike
  spf: true
hosts:
- cert_expires: Jan 29 11:25:54 2027 GMT
  host: spiro.bike
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spiro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spiro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spiro
provider_slug: spiro
slug: spiro-domain-security
source_filename: spiro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spiro.bike\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:25:54 2027 GMT\n  hsts: false\ndomains:\n- domain: spiro.bike\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spiro/security/spiro-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Bicycle
- Accessories
- Cleaning
- Cycling
---
