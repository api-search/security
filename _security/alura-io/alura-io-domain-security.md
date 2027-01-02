---
api_specs:
- filename: alura-io-etsy-api-openapi.yml
  format: yaml
  label: Alura Etsy API
  slug: alura-io-etsy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-etsy-api-openapi.yml
- filename: alura-io-events-api-openapi.yml
  format: yaml
  label: Alura Events API
  slug: alura-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-events-api-openapi.yml
- filename: alura-io-me-api-openapi.yml
  format: yaml
  label: Alura Me API
  slug: alura-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-me-api-openapi.yml
- filename: alura-io-research-api-openapi.yml
  format: yaml
  label: Alura Research API
  slug: alura-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-research-api-openapi.yml
- filename: alura-io-usage-api-openapi.yml
  format: yaml
  label: Alura Usage API
  slug: alura-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-usage-api-openapi.yml
- filename: alura-io-webhooks-api-openapi.yml
  format: yaml
  label: Alura Webhooks API
  slug: alura-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-webhooks-api-openapi.yml
- filename: alura-io-workspace-api-openapi.yml
  format: yaml
  label: Alura Workspace API
  slug: alura-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: alura.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 18 19:51:41 2027 GMT
  host: alura.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alura, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Alura
provider_slug: alura-io
slug: alura-io-domain-security
source_filename: alura-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alura.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 19:51:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: alura.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alura-io/security/alura-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Etsy
- E-Commerce
- Market Research
- Seller Tools
- Analytics
- Keyword Research
- MCP
---
