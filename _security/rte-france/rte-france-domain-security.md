---
api_specs:
- filename: rte-france-openapi-generated.yml
  format: yaml
  label: RTE Consumption API
  slug: consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rte-france/openapi/_ae-authored/rte-france-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rte-france.com
  spf: true
hosts:
- host: www.rte-france.com
  https: false
- cert_expires: Dec 22 09:51:10 2026 GMT
  host: data.rte-france.com
  hsts: false
  https: true
  tls_version: TLSv1.2
- cert_expires: Apr 18 07:26:29 2027 GMT
  host: digital.iservices.rte-france.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RTE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RTE, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RTE
provider_slug: rte-france
slug: rte-france-domain-security
source_filename: rte-france-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rte-france.com\n  https: false\n- host: data.rte-france.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 22 09:51:10 2026 GMT\n  hsts: false\n- host: digital.iservices.rte-france.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 18 07:26:29 2027 GMT\n  hsts: null\ndomains:\n- domain: rte-france.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rte-france/security/rte-france-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Energy
- Electricity
- Transmission System Operator
- Open Data
- France
- Grid
---
