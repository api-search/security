---
api_specs:
- filename: havenly-addresses-api-openapi.yml
  format: yaml
  label: Havenly Addresses API
  slug: havenly-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-addresses-api-openapi.yml
- filename: havenly-attribute-types-api-openapi.yml
  format: yaml
  label: Havenly Attribute Types API
  slug: havenly-attribute-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-attribute-types-api-openapi.yml
- filename: havenly-authentication-api-openapi.yml
  format: yaml
  label: Havenly Authentication API
  slug: havenly-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-authentication-api-openapi.yml
- filename: havenly-board-feedback-api-openapi.yml
  format: yaml
  label: Havenly Board Feedback API
  slug: havenly-board-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-board-feedback-api-openapi.yml
- filename: havenly-board-feedback-questions-api-openapi.yml
  format: yaml
  label: Havenly Board Feedback Questions API
  slug: havenly-board-feedback-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-board-feedback-questions-api-openapi.yml
- filename: havenly-board-products-api-openapi.yml
  format: yaml
  label: Havenly Board Products API
  slug: havenly-board-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-board-products-api-openapi.yml
- filename: havenly-searched-vendor-variants-api-openapi.yml
  format: yaml
  label: Havenly Searched Vendor Variants API
  slug: havenly-searched-vendor-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-searched-vendor-variants-api-openapi.yml
- filename: havenly-user-opinions-api-openapi.yml
  format: yaml
  label: Havenly User Opinions API
  slug: havenly-user-opinions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-user-opinions-api-openapi.yml
- filename: havenly-user-profile-api-openapi.yml
  format: yaml
  label: Havenly User Profile API
  slug: havenly-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-user-profile-api-openapi.yml
- filename: havenly-users-api-openapi.yml
  format: yaml
  label: Havenly Users API
  slug: havenly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-users-api-openapi.yml
- filename: havenly-vendor-variants-api-openapi.yml
  format: yaml
  label: Havenly Vendor Variants API
  slug: havenly-vendor-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/havenly/openapi/havenly-vendor-variants-api-openapi.yml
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
  domain: havenly.com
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
- cert_expires: Feb 13 15:39:30 2027 GMT
  host: havenly.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:59:39 2027 GMT
  host: api-docs.havenly.com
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
- cert_expires: Mar  7 20:59:39 2027 GMT
  host: api.havenly.com
  hsts: false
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
name: Havenly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Havenly, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Havenly
provider_slug: havenly
slug: havenly-domain-security
source_filename: havenly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: havenly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:39:30 2027 GMT\n  hsts: false\n- host: api-docs.havenly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:59:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.havenly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:59:39 2027 GMT\n  hsts: false\ndomains:\n- domain: havenly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - postman\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/havenly/security/havenly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Interior Design
- Home Decor
- Furniture
- E-Commerce
- Marketplace
- Design
- Retail
- Artificial Intelligence
---
