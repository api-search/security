---
api_specs:
- filename: breachhunter-getingeniousai-com-health-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Health API
  slug: breachhunter-getingeniousai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-health-api-openapi.yml
- filename: breachhunter-getingeniousai-com-scans-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Scans API
  slug: breachhunter-getingeniousai-com-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-scans-api-openapi.yml
- filename: breachhunter-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: BreachHunter (Ingenious AI) Usage API
  slug: breachhunter-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/breachhunter-getingeniousai-com/openapi/breachhunter-getingeniousai-com-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: getingeniousai.com
  spf: true
hosts:
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: breachhunter.getingeniousai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BreachHunter (Ingenious AI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BreachHunter (Ingenious AI), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BreachHunter (Ingenious AI)
provider_slug: breachhunter-getingeniousai-com
slug: breachhunter-getingeniousai-com-domain-security
source_filename: breachhunter-getingeniousai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: breachhunter.getingeniousai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getingeniousai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/breachhunter-getingeniousai-com/security/breachhunter-getingeniousai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Vulnerability Scanning
- Web
---
