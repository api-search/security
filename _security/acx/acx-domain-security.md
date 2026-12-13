---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: acxtherapeutics.com
  spf: false
hosts:
- cert_expires: Jan 18 06:27:24 2027 GMT
  host: www.acxtherapeutics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ACX Therapeutics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACX Therapeutics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ACX Therapeutics
provider_slug: acx
slug: acx-domain-security
source_filename: acx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.acxtherapeutics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 06:27:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acxtherapeutics.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acx/security/acx-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
