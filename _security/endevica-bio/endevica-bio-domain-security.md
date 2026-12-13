---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: endevicabio.com
  spf: true
hosts:
- cert_expires: Feb 24 06:56:54 2027 GMT
  host: www.endevicabio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Endevica Bio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Endevica Bio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Endevica Bio
provider_slug: endevica-bio
slug: endevica-bio-domain-security
source_filename: endevica-bio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.endevicabio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:56:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: endevicabio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/endevica-bio/security/endevica-bio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Therapeutics
- Peptide
- Metabolism
---
