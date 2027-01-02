---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: catenabiosciences.com
  spf: true
hosts:
- cert_expires: Feb 19 03:35:47 2027 GMT
  host: www.catenabiosciences.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Catena Biosciences Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Catena Biosciences, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Catena Biosciences
provider_slug: catena-biosciences
slug: catena-biosciences-domain-security
source_filename: catena-biosciences-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.catenabiosciences.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:35:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: catenabiosciences.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catena-biosciences/security/catena-biosciences-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biotechnology
- Drug Development
- Oncology
- Multi-Payload Conjugates
- Therapeutics
---
