---
api_specs:
- filename: getclerion-com-deploys-api-openapi.yml
  format: yaml
  label: Clerion Deploys API
  slug: getclerion-com-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-deploys-api-openapi.yml
- filename: getclerion-com-discovery-api-openapi.yml
  format: yaml
  label: Clerion Discovery API
  slug: getclerion-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-discovery-api-openapi.yml
- filename: getclerion-com-mcp-api-openapi.yml
  format: yaml
  label: Clerion MCP API
  slug: getclerion-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getclerion-com/openapi/getclerion-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - th75k6o8.up.railway.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: getclerion.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 15:52:03 2027 GMT
  host: getclerion.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:38:33 2027 GMT
  host: api.getclerion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Clerion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clerion, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Clerion
provider_slug: getclerion-com
slug: getclerion-com-domain-security
source_filename: getclerion-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getclerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:52:03 2027 GMT\n  hsts: false\n- host: api.getclerion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:38:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getclerion.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - th75k6o8.up.railway.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getclerion-com/security/getclerion-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Analytics
- Website Intelligence
- Founders
- Marketing
---
