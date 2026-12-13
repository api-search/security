---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: eyestem.com
  spf: true
hosts:
- cert_expires: Jun  5 04:49:27 2027 GMT
  host: eyestem.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eyestem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eyestem, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Eyestem
provider_slug: eyestem
slug: eyestem-domain-security
source_filename: eyestem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eyestem.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  5 04:49:27 2027 GMT\n  hsts: false\ndomains:\n- domain: eyestem.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eyestem/security/eyestem-domain-security.yml
summary_line: TLSv1.2
tags:
- Biotechnology
- Cell Therapy
- Ophthalmology
- Retinal Disease
- San Francisco
---
