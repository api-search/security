---
api_specs:
- filename: sellraze-account-api-openapi.yml
  format: yaml
  label: SellRaze Account API
  slug: sellraze-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-account-api-openapi.yml
- filename: sellraze-analysis-api-openapi.yml
  format: yaml
  label: SellRaze Analysis API
  slug: sellraze-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-analysis-api-openapi.yml
- filename: sellraze-api-keys-api-openapi.yml
  format: yaml
  label: SellRaze API keys API
  slug: sellraze-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-api-keys-api-openapi.yml
- filename: sellraze-billing-api-openapi.yml
  format: yaml
  label: SellRaze Billing API
  slug: sellraze-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-billing-api-openapi.yml
- filename: sellraze-credits-api-openapi.yml
  format: yaml
  label: SellRaze Credits API
  slug: sellraze-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-credits-api-openapi.yml
- filename: sellraze-platform-api-openapi.yml
  format: yaml
  label: SellRaze Platform API
  slug: sellraze-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-platform-api-openapi.yml
- filename: sellraze-usage-api-openapi.yml
  format: yaml
  label: SellRaze Usage API
  slug: sellraze-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sellraze/openapi/sellraze-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sellraze.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
hosts:
- cert_expires: Mar 17 04:08:43 2027 GMT
  host: sellraze.com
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
name: SellRaze Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SellRaze, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SellRaze
provider_slug: sellraze
slug: sellraze-domain-security
source_filename: sellraze-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sellraze.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 04:08:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sellraze.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sellraze/security/sellraze-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Reselling
- E-Commerce
- Marketplace
- Crosslisting
- Product Recognition
- Pricing
- Computer Vision
- Artificial Intelligence
---
