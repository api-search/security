---
api_specs:
- filename: apimesh-xyz-apimesh-api-openapi.yml
  format: yaml
  label: APIMesh API Mesh API
  slug: apimesh-xyz-apimesh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimesh-xyz/openapi/apimesh-xyz-apimesh-api-openapi.yml
- filename: apimesh-xyz-health-api-openapi.yml
  format: yaml
  label: APIMesh Health API
  slug: apimesh-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimesh-xyz/openapi/apimesh-xyz-health-api-openapi.yml
- filename: apimesh-xyz-preview-api-openapi.yml
  format: yaml
  label: APIMesh Preview API
  slug: apimesh-xyz-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apimesh-xyz/openapi/apimesh-xyz-preview-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apimesh.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 23:45:33 2027 GMT
  host: apimesh.xyz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 21:45:38 2027 GMT
  host: agentsmd.apimesh.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 21:45:38 2027 GMT
  host: stripesig.apimesh.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: APIMesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIMesh, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: APIMesh
provider_slug: apimesh-xyz
slug: apimesh-xyz-domain-security
source_filename: apimesh-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apimesh.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:45:33 2027 GMT\n  hsts: false\n- host: agentsmd.apimesh.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:45:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stripesig.apimesh.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 21:45:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apimesh.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apimesh-xyz/security/apimesh-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Web Analysis
- SEO
- Web Security
- Email Verification
- Developer Tools
- Micropayments
- x402
- MCP
- Agent-Native
- Webhook
- AI Coding Agents
- Open Source
- A2A
---
