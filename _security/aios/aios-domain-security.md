---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: notion.site
  spf: true
hosts:
- cert_expires: Jan 14 16:02:20 2027 GMT
  host: aiosmedical.notion.site
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AIOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AIOS
provider_slug: aios
slug: aios-domain-security
source_filename: aios-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiosmedical.notion.site\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 16:02:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: notion.site\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aios/security/aios-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI doctor
- GLP-1
- Pharmacy
- Healthcare
- European Market
---
