---
api_specs:
- filename: orderful-conversion-api-openapi.yml
  format: yaml
  label: Orderful Conversion API
  slug: orderful-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-conversion-api-openapi.yml
- filename: orderful-delivery-api-openapi.yml
  format: yaml
  label: Orderful Delivery API
  slug: orderful-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-delivery-api-openapi.yml
- filename: orderful-inbox-api-openapi.yml
  format: yaml
  label: Orderful Inbox API
  slug: orderful-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-inbox-api-openapi.yml
- filename: orderful-label-api-openapi.yml
  format: yaml
  label: Orderful Label API
  slug: orderful-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-label-api-openapi.yml
- filename: orderful-organization-api-openapi.yml
  format: yaml
  label: Orderful Organization API
  slug: orderful-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-organization-api-openapi.yml
- filename: orderful-poller-api-openapi.yml
  format: yaml
  label: Orderful Poller API
  slug: orderful-poller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-poller-api-openapi.yml
- filename: orderful-relationship-api-openapi.yml
  format: yaml
  label: Orderful Relationship API
  slug: orderful-relationship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-relationship-api-openapi.yml
- filename: orderful-transaction-api-openapi.yml
  format: yaml
  label: Orderful Transaction API
  slug: orderful-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-transaction-api-openapi.yml
- filename: orderful-transaction-v3-api-openapi.yml
  format: yaml
  label: Orderful Transaction (v3) API
  slug: orderful-transaction-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orderful/openapi/orderful-transaction-v3-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orderful.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jan 23 11:25:46 2027 GMT
  host: www.orderful.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 02:43:06 2027 GMT
  host: docs.orderful.com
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
- cert_expires: May  3 23:59:59 2027 GMT
  host: api.orderful.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Orderful Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orderful, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Orderful
provider_slug: orderful
slug: orderful-domain-security
source_filename: orderful-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.orderful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 11:25:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.orderful.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:43:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.orderful.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: orderful.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf:\
  \ true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orderful/security/orderful-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- EDI
- Electronic Data Interchange
- Supply Chain
- B2B
- Logistics
- Retail
- Transaction
- Integration
---
