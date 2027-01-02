---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: altaytherapeutics.com
  spf: true
hosts:
- cert_expires: Feb 14 16:55:13 2027 GMT
  host: www.altaytherapeutics.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Altay Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altay Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Altay Therapeutics
provider_slug: altay-therapeutics
slug: altay-therapeutics-domain-security
source_filename: altay-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.altaytherapeutics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:55:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: altaytherapeutics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/altay-therapeutics/security/altay-therapeutics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Drug Discovery
- Therapeutics
- Transcription Factors
- FSHD
- Oncology
- Small Molecule
---
