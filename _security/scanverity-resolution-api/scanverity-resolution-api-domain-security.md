---
api_specs:
- filename: scanverity-resolution-api-resolution-assessments-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Resolution assessments API
  slug: scanverity-resolution-api-resolution-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-resolution-assessments-api-openapi.yml
- filename: scanverity-resolution-api-resolution-usage-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Resolution usage API
  slug: scanverity-resolution-api-resolution-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-resolution-usage-api-openapi.yml
- filename: scanverity-resolution-api-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Scanverity Resolution API Webhook endpoints API
  slug: scanverity-resolution-api-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanverity-resolution-api/openapi/scanverity-resolution-api-webhook-endpoints-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: scanverity.com
  spf: true
hosts:
- cert_expires: Jan 17 23:53:55 2027 GMT
  host: www.scanverity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 18 07:33:53 2027 GMT
  host: scanverity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Scanverity Resolution API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scanverity Resolution API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Scanverity Resolution API
provider_slug: scanverity-resolution-api
slug: scanverity-resolution-api-domain-security
source_filename: scanverity-resolution-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scanverity.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:53:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: scanverity.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 07:33:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scanverity.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scanverity-resolution-api/security/scanverity-resolution-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prediction Markets
- Resolution Risk
- Market Intelligence
- Due Diligence
- Webhook
- OpenAPI
- Fintech
- Risk Analytics
- Polymarket
- Event Contracts
---
