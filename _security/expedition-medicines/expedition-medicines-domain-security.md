---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: expeditionmedicines.com
  spf: true
hosts:
- cert_expires: Jan  8 07:56:52 2027 GMT
  host: expeditionmedicines.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Expedition Medicines Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Expedition Medicines, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Expedition Medicines
provider_slug: expedition-medicines
slug: expedition-medicines-domain-security
source_filename: expedition-medicines-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: expeditionmedicines.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 07:56:52 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: expeditionmedicines.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/expedition-medicines/security/expedition-medicines-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Biotechnology
- Artificial Intelligence
- Drug Discovery
- Platform
- Healthcare
---
