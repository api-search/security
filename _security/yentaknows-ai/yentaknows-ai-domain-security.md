---
api_specs:
- filename: yentaknows-ai-public-api-openapi.yml
  format: yaml
  label: Yenta Public API
  slug: yentaknows-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yentaknows-ai/openapi/yentaknows-ai-public-api-openapi.yml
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
  domain: yentaknows.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 12:04:29 2027 GMT
  host: yentaknows.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: dev.yentaknows.ai
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 04:43:18 2027 GMT
  host: mcp.yentaknows.ai
  hsts: true
  hsts_max_age: 3600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Yenta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yenta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Yenta
provider_slug: yentaknows-ai
slug: yentaknows-ai-domain-security
source_filename: yentaknows-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yentaknows.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 12:04:29 2027 GMT\n  hsts: false\n- host: dev.yentaknows.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\n- host: mcp.yentaknows.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 04:43:18 2027 GMT\n  hsts: true\n  hsts_max_age: 3600\ndomains:\n- domain: yentaknows.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yentaknows-ai/security/yentaknows-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Hospitality
- Analytics
- Artificial Intelligence
- Guest Experience
---
