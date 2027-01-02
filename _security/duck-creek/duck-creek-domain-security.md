---
api_specs:
- filename: duck-creek-billing-api-openapi.yml
  format: yaml
  label: Duck Creek Billing API
  slug: duck-creek-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-creek/openapi/duck-creek-billing-api-openapi.yml
- filename: duck-creek-claims-api-openapi.yml
  format: yaml
  label: Duck Creek Claims API
  slug: duck-creek-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-creek/openapi/duck-creek-claims-api-openapi.yml
- filename: duck-creek-policies-api-openapi.yml
  format: yaml
  label: duck-creek Policies API
  slug: duck-creek-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-creek/openapi/duck-creek-policies-api-openapi.yml
- filename: duck-creek-products-api-openapi.yml
  format: yaml
  label: duck-creek Products API
  slug: duck-creek-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-creek/openapi/duck-creek-products-api-openapi.yml
- filename: duck-creek-quotes-api-openapi.yml
  format: yaml
  label: duck-creek Quotes API
  slug: duck-creek-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duck-creek/openapi/duck-creek-quotes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: duckcreek.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: duckcreek.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 11:48:57 2027 GMT
  host: www.duckcreek.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: duckcreek.dev
  https: false
  https_record:
    present: false
- host: api.duckcreek.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Duck Creek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Duck Creek, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Duck Creek
provider_slug: duck-creek
slug: duck-creek-domain-security
source_filename: duck-creek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.duckcreek.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 11:48:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: duckcreek.dev\n  https_record:\n    present: false\n  https: false\n- host: api.duckcreek.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: duckcreek.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: duckcreek.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx:\
  \ 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/duck-creek/security/duck-creek-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Payments
- Claims
- Payment Processing
- Product
---
