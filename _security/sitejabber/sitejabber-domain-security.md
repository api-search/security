---
api_specs:
- filename: sitejabber-authentication-api-openapi.yml
  format: yaml
  label: SiteJabber Authentication API
  slug: sitejabber-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-authentication-api-openapi.yml
- filename: sitejabber-business-info-api-openapi.yml
  format: yaml
  label: SiteJabber Business Info API
  slug: sitejabber-business-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-business-info-api-openapi.yml
- filename: sitejabber-business-questions-api-openapi.yml
  format: yaml
  label: SiteJabber Business Questions API
  slug: sitejabber-business-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-business-questions-api-openapi.yml
- filename: sitejabber-messages-api-openapi.yml
  format: yaml
  label: SiteJabber Messages API
  slug: sitejabber-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-messages-api-openapi.yml
- filename: sitejabber-partners-api-openapi.yml
  format: yaml
  label: SiteJabber Partners API
  slug: sitejabber-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-partners-api-openapi.yml
- filename: sitejabber-privacy-api-openapi.yml
  format: yaml
  label: SiteJabber Privacy API
  slug: sitejabber-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-privacy-api-openapi.yml
- filename: sitejabber-product-questions-api-openapi.yml
  format: yaml
  label: SiteJabber Product Questions API
  slug: sitejabber-product-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-product-questions-api-openapi.yml
- filename: sitejabber-product-review-requests-api-openapi.yml
  format: yaml
  label: SiteJabber Product Review Requests API
  slug: sitejabber-product-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-product-review-requests-api-openapi.yml
- filename: sitejabber-product-reviews-api-openapi.yml
  format: yaml
  label: SiteJabber Product Reviews API
  slug: sitejabber-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-product-reviews-api-openapi.yml
- filename: sitejabber-products-api-openapi.yml
  format: yaml
  label: SiteJabber Products API
  slug: sitejabber-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-products-api-openapi.yml
- filename: sitejabber-resolution-attempts-api-openapi.yml
  format: yaml
  label: SiteJabber Resolution Attempts API
  slug: sitejabber-resolution-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-resolution-attempts-api-openapi.yml
- filename: sitejabber-review-comments-api-openapi.yml
  format: yaml
  label: SiteJabber Review Comments API
  slug: sitejabber-review-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-review-comments-api-openapi.yml
- filename: sitejabber-review-requests-api-openapi.yml
  format: yaml
  label: SiteJabber Review Requests API
  slug: sitejabber-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-review-requests-api-openapi.yml
- filename: sitejabber-reviews-api-openapi.yml
  format: yaml
  label: SiteJabber Reviews API
  slug: sitejabber-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitejabber/openapi/sitejabber-reviews-api-openapi.yml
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
  domain: smartcustomer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sitejabber.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 20:45:07 2027 GMT
  host: www.smartcustomer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 22:41:47 2027 GMT
  host: api.sitejabber.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 20:45:07 2027 GMT
  host: api.smartcustomer.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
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
name: SiteJabber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SiteJabber, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SiteJabber
provider_slug: sitejabber
slug: sitejabber-domain-security
source_filename: sitejabber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartcustomer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:45:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sitejabber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 22:41:47 2027 GMT\n  hsts: false\n- host: api.smartcustomer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:45:07 2027 GMT\n  hsts: false\ndomains:\n- domain: smartcustomer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sitejabber.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sitejabber/security/sitejabber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Reviews
- Consumer Reviews
- Product Reviews
- Reputation Management
- Reviews Management
- E-Commerce
- Trust and Safety
- Google Seller Ratings
- Customer Feedback
- Ratings
- Privacy
---
