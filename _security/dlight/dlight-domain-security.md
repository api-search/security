---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: dlight.com
  spf: true
hosts:
- cert_expires: Jan 24 10:42:29 2027 GMT
  host: dlight.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: d.light Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for d.light, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: d.light
provider_slug: dlight
slug: dlight-domain-security
source_filename: dlight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dlight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 10:42:29 2027 GMT\n  hsts: false\ndomains:\n- domain: dlight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dlight/security/dlight-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Solar
- Energy
- Lighting
- Off-Grid
- Development
---
