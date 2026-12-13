---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: worldgdp.org
  spf: true
hosts:
- cert_expires: Jan  9 07:28:18 2027 GMT
  host: worldgdp.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: World GDP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World GDP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: World GDP
provider_slug: worldgdp-org
slug: worldgdp-org-domain-security
source_filename: worldgdp-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worldgdp.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 07:28:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: worldgdp.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worldgdp-org/security/worldgdp-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Economy
- Data
- Analytics
- GDP
---
