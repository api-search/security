---
api_specs:
- filename: contra-public-api-api-openapi.yml
  format: yaml
  label: Contra Public Api
  slug: contra-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contra/openapi/contra-public-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: contra.com
  spf: true
hosts:
- cert_expires: Jan 12 04:07:49 2027 GMT
  host: contra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Contra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Contra
provider_slug: contra
slug: contra-domain-security
source_filename: contra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 04:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: contra.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contra/security/contra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Future Of Work
- Freelance Marketplace
- Talent
- Hiring
- Professional Network
- MCP
- Developer API
---
