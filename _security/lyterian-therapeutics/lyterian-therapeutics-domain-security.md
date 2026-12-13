---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lyterian.com
  spf: true
hosts:
- cert_expires: Apr 17 22:53:02 2027 GMT
  host: lyterian.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lyterian Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lyterian Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lyterian Therapeutics
provider_slug: lyterian-therapeutics
slug: lyterian-therapeutics-domain-security
source_filename: lyterian-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lyterian.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 22:53:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lyterian.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lyterian-therapeutics/security/lyterian-therapeutics-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Biotechnology
- Therapeutics
- Drug Discovery
- Protein Homeostasis
- Company
---
