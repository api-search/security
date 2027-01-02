---
api_specs:
- filename: sps-commerce-submission-api-openapi.yml
  format: yaml
  label: SPS Commerce Trading Partner Submission API
  slug: sps-commerce-trading-partner-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-submission-api-openapi.yml
- filename: sps-commerce-inventory-api-openapi.yml
  format: yaml
  label: SPS Commerce Inventory API
  slug: sps-commerce-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-inventory-api-openapi.yml
- filename: sps-commerce-import-api-openapi.yml
  format: yaml
  label: SPS Commerce Import API
  slug: sps-commerce-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sps-commerce/openapi/sps-commerce-import-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spscommerce.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Dec 30 13:37:06 2026 GMT
  host: www.spscommerce.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: developercenter.spscommerce.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: api.spscommerce.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SPS Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SPS Commerce, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SPS Commerce
provider_slug: sps-commerce
slug: sps-commerce-domain-security
source_filename: sps-commerce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spscommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 30 13:37:06 2026 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developercenter.spscommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.spscommerce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: spscommerce.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sps-commerce/security/sps-commerce-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- EDI
- Retail
- Supply Chain
- Commerce
- Trading Partners
- API Standards
---
