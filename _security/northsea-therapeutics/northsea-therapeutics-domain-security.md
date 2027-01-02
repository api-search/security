---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: northseatherapeutics.com
  spf: true
hosts:
- cert_expires: Jun 25 08:16:06 2027 GMT
  host: northseatherapeutics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NorthSea Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NorthSea Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: NorthSea Therapeutics
provider_slug: northsea-therapeutics
slug: northsea-therapeutics-domain-security
source_filename: northsea-therapeutics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: northseatherapeutics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 08:16:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: northseatherapeutics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/northsea-therapeutics/security/northsea-therapeutics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Rare Disease
- Clinical Trials
- SEFA Platform
---
