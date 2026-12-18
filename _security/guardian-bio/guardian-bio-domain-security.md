---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: guardian-bio.com
  spf: true
hosts:
- cert_expires: Apr 11 10:54:11 2027 GMT
  host: www.guardian-bio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Guardian Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guardian Bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Guardian Bio
provider_slug: guardian-bio
slug: guardian-bio-domain-security
source_filename: guardian-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guardian-bio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 10:54:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: guardian-bio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guardian-bio/security/guardian-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Biotechnology
- Cell Therapy
- Immunotherapy
- Oncology
- Dendritic Cells
- Y Combinator
---
