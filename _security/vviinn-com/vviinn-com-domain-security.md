---
api_specs:
- filename: vviinn-com-alpha-api-openapi.yml
  format: yaml
  label: vviinn Alpha API
  slug: vviinn-com-alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-alpha-api-openapi.yml
- filename: vviinn-com-mcp-api-openapi.yml
  format: yaml
  label: vviinn MCP API
  slug: vviinn-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-mcp-api-openapi.yml
- filename: vviinn-com-product-management-api-openapi.yml
  format: yaml
  label: vviinn Product Management API
  slug: vviinn-com-product-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-product-management-api-openapi.yml
- filename: vviinn-com-services-api-openapi.yml
  format: yaml
  label: vviinn Services API
  slug: vviinn-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vviinn-com/openapi/vviinn-com-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vviinn.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 18:43:26 2027 GMT
  host: vviinn.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:20:17 2027 GMT
  host: docs.vviinn.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 12:38:42 2027 GMT
  host: api.vviinn.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: vviinn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for vviinn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: vviinn
provider_slug: vviinn-com
slug: vviinn-com-domain-security
source_filename: vviinn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vviinn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:43:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.vviinn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:20:17 2027 GMT\n  hsts: false\n- host: api.vviinn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:38:42 2027 GMT\n  hsts: null\ndomains:\n- domain: vviinn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vviinn-com/security/vviinn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Commerce
- Search
- Discovery
- Artificial Intelligence
- Product Data
- Semantic
- Visual Search
---
