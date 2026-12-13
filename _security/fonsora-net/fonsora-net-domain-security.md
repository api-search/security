---
api_specs:
- filename: fonsora-net-data-api-openapi.yml
  format: yaml
  label: Fonsora Data API
  slug: fonsora-net-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fonsora-net/openapi/fonsora-net-data-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: fonsora.net
  spf: true
hosts:
- cert_expires: Jan 26 00:31:11 2027 GMT
  host: fonsora.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fonsora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fonsora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fonsora
provider_slug: fonsora-net
slug: fonsora-net-domain-security
source_filename: fonsora-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fonsora.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:31:11 2027 GMT\n  hsts: false\ndomains:\n- domain: fonsora.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fonsora-net/security/fonsora-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Data
- Catalog
- Artificial Intelligence
- Datasets
---
