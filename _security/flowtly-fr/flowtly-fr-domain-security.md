---
api_specs:
- filename: flowtly-fr-openapi.yml
  format: yaml
  label: Flowtly API
  slug: flowtly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowtly-fr/openapi/flowtly-fr-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: flowtly.fr
  spf: true
hosts:
- cert_expires: Jan 11 11:45:54 2027 GMT
  host: flowtly.fr
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flowtly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowtly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Flowtly
provider_slug: flowtly-fr
slug: flowtly-fr-domain-security
source_filename: flowtly-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowtly.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 11:45:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: flowtly.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowtly-fr/security/flowtly-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- ERP
- Invoicing
- Human Resources
- Time Tracking
- Project Management
- CRM
- MCP
---
