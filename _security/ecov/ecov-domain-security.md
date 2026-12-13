---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: ecov.com
  spf: false
hosts:
- cert_expires: Jan  4 09:27:50 2027 GMT
  host: www.ecov.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ecov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecov, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Ecov
provider_slug: ecov
slug: ecov-domain-security
source_filename: ecov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ecov.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 09:27:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: ecov.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecov/security/ecov-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Non-Profit
- Cow Protection
- Sustainable Agriculture
- Community
---
