---
api_specs:
- filename: passport-cart-api-openapi.yml
  format: yaml
  label: Passport Cart API
  slug: passport-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-cart-api-openapi.yml
- filename: passport-order-api-openapi.yml
  format: yaml
  label: Passport Order API
  slug: passport-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-order-api-openapi.yml
- filename: passport-product-price-api-openapi.yml
  format: yaml
  label: Passport Product Price API
  slug: passport-product-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-product-price-api-openapi.yml
- filename: passport-rate-api-openapi.yml
  format: yaml
  label: Passport Rate API
  slug: passport-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-rate-api-openapi.yml
- filename: passport-ship-api-openapi.yml
  format: yaml
  label: Passport Ship API
  slug: passport-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-ship-api-openapi.yml
- filename: passport-tax-and-duty-api-openapi.yml
  format: yaml
  label: Passport Tax And Duty API
  slug: passport-tax-and-duty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-tax-and-duty-api-openapi.yml
- filename: passport-void-api-openapi.yml
  format: yaml
  label: Passport Void API
  slug: passport-void-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-void-api-openapi.yml
- filename: passport-health-check-api-openapi.yml
  format: yaml
  label: Passport Health Check API
  slug: passport-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-health-check-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: passportglobal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - miro
  - notion
  - openai
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: passportshipping.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - miro
  - openai
hosts:
- cert_expires: Jan 16 18:01:54 2027 GMT
  host: passportglobal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 18:01:54 2027 GMT
  host: docs.passportglobal.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 18:57:22 2027 GMT
  host: api.passportshipping.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Passport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passport, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Passport
provider_slug: passport
slug: passport-domain-security
source_filename: passport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passportglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 18:01:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.passportglobal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 18:01:54 2027 GMT\n  hsts: false\n- host: api.passportshipping.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 18:57:22 2027 GMT\n  hsts: null\ndomains:\n- domain: passportglobal.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - miro\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: passportshipping.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - google\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passport/security/passport-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Shipping
- Logistics
- Cross-border eCommerce
- International Shipping
- Customs Compliance
- Landed Cost
- Duties and Taxes
- Parcel Delivery
- E-Commerce
- Merchant of Record
- Trade Compliance
---
