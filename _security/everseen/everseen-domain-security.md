---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: everseen.com
  spf: true
hosts:
- cert_expires: Jan 22 09:57:11 2027 GMT
  host: everseen.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Everseen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Everseen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Everseen
provider_slug: everseen
slug: everseen-domain-security
source_filename: everseen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: everseen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 09:57:11 2027 GMT\n  hsts: false\ndomains:\n- domain: everseen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/everseen/security/everseen-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Retail
- Artificial Intelligence
- Vision
- Loss Prevention
- Retail Intelligence
---
