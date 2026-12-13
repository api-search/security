---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: svg.farm
  spf: true
hosts:
- cert_expires: Jan 18 12:44:31 2027 GMT
  host: svg.farm
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SVGFarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVGFarm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SVGFarm
provider_slug: svg-farm
slug: svg-farm-domain-security
source_filename: svg-farm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svg.farm\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:44:31 2027 GMT\n  hsts: false\ndomains:\n- domain: svg.farm\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svg-farm/security/svg-farm-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Icons
- Free
- Search
- Collaboration
---
