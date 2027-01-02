---
api_specs:
- filename: huodouai-com-a2a-api-openapi.yml
  format: yaml
  label: Huodouai Hub A2A标准 API
  slug: huodouai-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-a2a-api-openapi.yml
- filename: huodouai-com-api-api-openapi.yml
  format: yaml
  label: Huodouai Hub 中枢真值API API
  slug: huodouai-com-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-api-api-openapi.yml
- filename: huodouai-com-default-api-openapi.yml
  format: yaml
  label: Huodouai Hub 审核管理 API
  slug: huodouai-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-default-api-openapi.yml
- filename: huodouai-com-oauth-oidc-api-openapi.yml
  format: yaml
  label: Huodouai Hub O Auth/OIDC API
  slug: huodouai-com-oauth-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huodouai-com/openapi/huodouai-com-oauth-oidc-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huodouai.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 21 05:53:58 2027 GMT
  host: huodouai.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Huodouai Hub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huodouai Hub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Huodouai Hub
provider_slug: huodouai-com
slug: huodouai-com-domain-security
source_filename: huodouai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: huodouai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 05:53:58 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: huodouai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huodouai-com/security/huodouai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AIOS
- MCP
- Compute
---
