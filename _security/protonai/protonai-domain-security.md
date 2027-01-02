---
api_specs:
- filename: protonai-call-notes-api-openapi.yml
  format: yaml
  label: Proton.ai Call Notes API
  slug: protonai-call-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-call-notes-api-openapi.yml
- filename: protonai-contacts-api-openapi.yml
  format: yaml
  label: Proton.ai Contacts API
  slug: protonai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-contacts-api-openapi.yml
- filename: protonai-custom-fields-api-openapi.yml
  format: yaml
  label: Proton.ai Custom Fields API
  slug: protonai-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-custom-fields-api-openapi.yml
- filename: protonai-customers-api-openapi.yml
  format: yaml
  label: Proton.ai Customers API
  slug: protonai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-customers-api-openapi.yml
- filename: protonai-leads-api-openapi.yml
  format: yaml
  label: Proton.ai Leads API
  slug: protonai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-leads-api-openapi.yml
- filename: protonai-opportunities-api-openapi.yml
  format: yaml
  label: Proton.ai Opportunities API
  slug: protonai-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-opportunities-api-openapi.yml
- filename: protonai-product-initiatives-api-openapi.yml
  format: yaml
  label: Proton.ai Product Initiatives API
  slug: protonai-product-initiatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-product-initiatives-api-openapi.yml
- filename: protonai-quotes-api-openapi.yml
  format: yaml
  label: Proton.ai Quotes API
  slug: protonai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-quotes-api-openapi.yml
- filename: protonai-recommendations-api-openapi.yml
  format: yaml
  label: Proton.ai Recommendations API
  slug: protonai-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-recommendations-api-openapi.yml
- filename: protonai-search-api-openapi.yml
  format: yaml
  label: Proton.ai Search API
  slug: protonai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-search-api-openapi.yml
- filename: protonai-tasks-api-openapi.yml
  format: yaml
  label: Proton.ai Tasks API
  slug: protonai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-tasks-api-openapi.yml
- filename: protonai-tracking-api-openapi.yml
  format: yaml
  label: Proton.ai Tracking API
  slug: protonai-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/protonai/openapi/protonai-tracking-api-openapi.yml
- filename: postman.yaml
  format: yaml
  label: Proton API
  slug: proton-api
  spec_type: Postman
  url: https://api.proton.ai/
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: proton.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - postman
hosts:
- cert_expires: Jan 28 19:09:34 2027 GMT
  host: www.proton.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 19:03:20 2027 GMT
  host: api.proton.ai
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
name: Proton.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proton.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Proton.ai
provider_slug: protonai
slug: protonai-domain-security
source_filename: protonai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.proton.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.proton.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:03:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proton.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/protonai/security/protonai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Sales
- Distribution
- Artificial Intelligence
- Recommendations
- B2B
- Wholesale Distribution
---
