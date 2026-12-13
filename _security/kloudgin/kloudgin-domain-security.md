---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: kloudgin.com
  spf: true
hosts:
- cert_expires: Jan 25 07:03:36 2027 GMT
  host: kloudgin.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KloudGin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KloudGin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: KloudGin
provider_slug: kloudgin
slug: kloudgin-domain-security
source_filename: kloudgin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kloudgin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:03:36 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: kloudgin.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kloudgin/security/kloudgin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Utility
- Data
- Compliance
- Asset Management
- Public Sector
---
