---
api_specs:
- filename: amazon-business-ab-invoice-api-openapi.yml
  format: yaml
  label: Amazon Business Ab Invoice API
  slug: amazon-business-ab-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-business/openapi/amazon-business-ab-invoice-api-openapi.yml
- filename: amazon-business-cart-api-openapi.yml
  format: yaml
  label: Amazon Business Cart API
  slug: amazon-business-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-business/openapi/amazon-business-cart-api-openapi.yml
- filename: amazon-business-ordering-api-openapi.yml
  format: yaml
  label: Amazon Business Ordering API
  slug: amazon-business-ordering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-business/openapi/amazon-business-ordering-api-openapi.yml
- filename: amazon-business-products-api-openapi.yml
  format: yaml
  label: Amazon Business Products API
  slug: amazon-business-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-business/openapi/amazon-business-products-api-openapi.yml
- filename: amazon-business-reports-api-openapi.yml
  format: yaml
  label: Amazon Business Reports API
  slug: amazon-business-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-business/openapi/amazon-business-reports-api-openapi.yml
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
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: May 19 23:59:59 2027 GMT
  host: business.amazon.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: docs.business.amazon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: na.business-api.amazon.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon Business Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Business, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Business
provider_slug: amazon-business
slug: amazon-business-domain-security
source_filename: amazon-business-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: business.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\n- host: docs.business.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: na.business-api.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  -\
  \ stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-business/security/amazon-business-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Procurement
- Marketplace
- Bulk Purchasing
---
