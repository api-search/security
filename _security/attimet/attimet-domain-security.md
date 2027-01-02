---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: attimet.com
  spf: true
hosts:
- cert_expires: Feb  9 05:06:05 2027 GMT
  host: attimet.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: attimet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for attimet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: attimet
provider_slug: attimet
slug: attimet-domain-security
source_filename: attimet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: attimet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:06:05 2027 GMT\n  hsts: false\ndomains:\n- domain: attimet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attimet/security/attimet-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Finance
- Trading
- Artificial Intelligence
- Financial Markets
- Forecasting
- Y Combinator
---
