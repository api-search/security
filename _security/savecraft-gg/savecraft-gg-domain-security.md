---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: savecraft.gg
  spf: true
hosts:
- cert_expires: Jan 21 20:07:46 2027 GMT
  host: savecraft.gg
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Savecraft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Savecraft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Savecraft
provider_slug: savecraft-gg
slug: savecraft-gg-domain-security
source_filename: savecraft-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: savecraft.gg\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 20:07:46 2027 GMT\n  hsts: false\ndomains:\n- domain: savecraft.gg\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/savecraft-gg/security/savecraft-gg-domain-security.yml
summary_line: TLSv1.3
tags:
- Gaming
- Artificial Intelligence
- Companion
- Open Source
- Save Management
---
