---
api_specs:
- filename: saasrfp-com-bids-api-openapi.yml
  format: yaml
  label: SaaS RFP Bids API
  slug: saasrfp-com-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-bids-api-openapi.yml
- filename: saasrfp-com-me-api-openapi.yml
  format: yaml
  label: SaaS RFP Me API
  slug: saasrfp-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-me-api-openapi.yml
- filename: saasrfp-com-products-api-openapi.yml
  format: yaml
  label: SaaS RFP Products API
  slug: saasrfp-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-products-api-openapi.yml
- filename: saasrfp-com-rfps-api-openapi.yml
  format: yaml
  label: SaaS RFP Rfps API
  slug: saasrfp-com-rfps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-rfps-api-openapi.yml
- filename: saasrfp-com-search-api-openapi.yml
  format: yaml
  label: SaaS RFP Search API
  slug: saasrfp-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-search-api-openapi.yml
- filename: saasrfp-com-vendors-api-openapi.yml
  format: yaml
  label: SaaS RFP Vendors API
  slug: saasrfp-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saasrfp-com/openapi/saasrfp-com-vendors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: saasrfp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 01:28:47 2027 GMT
  host: saasrfp.com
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
name: SaaS RFP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SaaS RFP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SaaS RFP
provider_slug: saasrfp-com
slug: saasrfp-com-domain-security
source_filename: saasrfp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saasrfp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 01:28:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saasrfp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saasrfp-com/security/saasrfp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Marketplace
- Procurement
- Pricing
- B2B
---
