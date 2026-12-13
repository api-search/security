---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: svgrid.com
  spf: false
hosts:
- cert_expires: Jan 28 00:14:20 2027 GMT
  host: svgrid.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SvGrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SvGrid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SvGrid
provider_slug: svgrid-com
slug: svgrid-com-domain-security
source_filename: svgrid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svgrid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 00:14:20 2027 GMT\n  hsts: false\ndomains:\n- domain: svgrid.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svgrid-com/security/svgrid-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Data Grid
- Svelte
- Open Source
- UI Component
- JavaScript
---
