---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: junction.bio
  spf: true
hosts:
- cert_expires: Jan 28 01:18:52 2027 GMT
  host: www.junction.bio
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Junction Bioscience Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Junction Bioscience, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Junction Bioscience
provider_slug: junction-bioscience
slug: junction-bioscience-domain-security
source_filename: junction-bioscience-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.junction.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:18:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: junction.bio\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/junction-bioscience/security/junction-bioscience-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biotechnology
- Structural Biology
- Drug Discovery
- Scientific Instruments
- Y Combinator
---
