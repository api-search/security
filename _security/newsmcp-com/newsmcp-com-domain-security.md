---
api_specs:
- filename: newsmcp-com-health-api-openapi.yml
  format: yaml
  label: NewsMCP Health API
  slug: newsmcp-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsmcp-com/openapi/newsmcp-com-health-api-openapi.yml
- filename: newsmcp-com-limits-api-openapi.yml
  format: yaml
  label: NewsMCP Limits API
  slug: newsmcp-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsmcp-com/openapi/newsmcp-com-limits-api-openapi.yml
- filename: newsmcp-com-news-api-openapi.yml
  format: yaml
  label: NewsMCP News API
  slug: newsmcp-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsmcp-com/openapi/newsmcp-com-news-api-openapi.yml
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
  domain: newsmcp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 02:32:35 2027 GMT
  host: newsmcp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:53:15 2027 GMT
  host: api.newsmcp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NewsMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NewsMCP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: NewsMCP
provider_slug: newsmcp-com
slug: newsmcp-com-domain-security
source_filename: newsmcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: newsmcp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:32:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.newsmcp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:53:15 2027 GMT\n  hsts: null\ndomains:\n- domain: newsmcp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newsmcp-com/security/newsmcp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- News
- Artificial Intelligence
- News API
- MCP
- Aggregation
---
