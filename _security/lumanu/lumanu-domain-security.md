---
api_specs:
- filename: lumanu-funding-api-openapi.yml
  format: yaml
  label: Lumanu Funding API
  slug: lumanu-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-funding-api-openapi.yml
- filename: lumanu-payable-api-openapi.yml
  format: yaml
  label: Lumanu Payable API
  slug: lumanu-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-payable-api-openapi.yml
- filename: lumanu-role-api-openapi.yml
  format: yaml
  label: Lumanu Role API
  slug: lumanu-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-role-api-openapi.yml
- filename: lumanu-user-api-openapi.yml
  format: yaml
  label: Lumanu User API
  slug: lumanu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-user-api-openapi.yml
- filename: lumanu-workspace-api-openapi.yml
  format: yaml
  label: Lumanu Workspace API
  slug: lumanu-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumanu/openapi/lumanu-workspace-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lumanu.com
  spf: true
hosts:
- cert_expires: Jan 20 14:13:20 2027 GMT
  host: www.lumanu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumanu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumanu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lumanu
provider_slug: lumanu
slug: lumanu-domain-security
source_filename: lumanu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lumanu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 14:13:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lumanu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumanu/security/lumanu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Compliance
- Creator Economy
- Fintech
---
