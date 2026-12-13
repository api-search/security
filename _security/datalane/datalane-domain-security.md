---
api_specs:
- filename: datalane-campaigns-api-openapi.yml
  format: yaml
  label: DataLane Campaigns API
  slug: datalane-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalane/openapi/datalane-campaigns-api-openapi.yml
- filename: datalane-organization-api-openapi.yml
  format: yaml
  label: DataLane Organization API
  slug: datalane-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalane/openapi/datalane-organization-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: datalane.com
  spf: false
hosts:
- cert_expires: Feb 15 20:36:20 2027 GMT
  host: docs.datalane.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 12:44:14 2027 GMT
  host: api.datalane.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataLane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataLane, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: DataLane
provider_slug: datalane
slug: datalane-domain-security
source_filename: datalane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.datalane.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:36:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.datalane.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:44:14 2027 GMT\n  hsts: null\ndomains:\n- domain: datalane.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datalane/security/datalane-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Marketing
- Small Business
- Analytics
- Data-Graph
---
