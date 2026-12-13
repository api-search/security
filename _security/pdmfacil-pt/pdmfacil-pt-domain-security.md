---
api_specs:
- filename: pdmfacil-pt-agent-api-openapi.yml
  format: yaml
  label: PDMFacil Agent API
  slug: pdmfacil-pt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdmfacil-pt/openapi/pdmfacil-pt-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdmfacil.pt
  spf: true
hosts:
- cert_expires: Feb  2 16:02:23 2027 GMT
  host: pdmfacil.pt
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDMFacil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDMFacil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PDMFacil
provider_slug: pdmfacil-pt
slug: pdmfacil-pt-domain-security
source_filename: pdmfacil-pt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdmfacil.pt\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:02:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdmfacil.pt\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdmfacil-pt/security/pdmfacil-pt-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- GIS
- Real Estate
- Portugal
- Urban Planning
- Data API
---
