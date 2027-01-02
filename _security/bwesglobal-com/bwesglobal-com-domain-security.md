---
api_specs:
- filename: bwesglobal-com-openapi.yml
  format: yaml
  label: SeaPing Sea Route API
  slug: seaping-sea-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bwesglobal-com/openapi/bwesglobal-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: bwesglobal.com
  spf: true
hosts:
- cert_expires: Mar 11 07:14:06 2027 GMT
  host: seaping.bwesglobal.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SeaPing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeaPing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SeaPing
provider_slug: bwesglobal-com
slug: bwesglobal-com-domain-security
source_filename: bwesglobal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seaping.bwesglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 07:14:06 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: bwesglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bwesglobal-com/security/bwesglobal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Maritime
- Shipping
- Routing
- Logistics
- Geospatial
- MCP
- Voyage Planning
---
