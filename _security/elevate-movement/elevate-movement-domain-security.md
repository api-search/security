---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: elevatemovement.com
  spf: true
hosts:
- cert_expires: Jan 27 14:49:42 2027 GMT
  host: www.elevatemovement.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elevate Movement Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elevate Movement, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Elevate Movement
provider_slug: elevate-movement
slug: elevate-movement-domain-security
source_filename: elevate-movement-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elevatemovement.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elevatemovement.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elevate-movement/security/elevate-movement-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Medical
- Orthotics
- Mobility
- Prosthetics
---
