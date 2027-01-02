---
api_specs:
- filename: loudcrowd-attribution-events-api-api-openapi.yml
  format: yaml
  label: LoudCrowd Attribution Events API
  slug: loudcrowd-attribution-events-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-attribution-events-api-api-openapi.yml
- filename: loudcrowd-brand-api-api-openapi.yml
  format: yaml
  label: LoudCrowd Brand API
  slug: loudcrowd-brand-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-brand-api-api-openapi.yml
- filename: loudcrowd-product-data-api-openapi.yml
  format: yaml
  label: LoudCrowd Product Data API
  slug: loudcrowd-product-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-product-data-api-openapi.yml
- filename: loudcrowd-storefrontambassador-api-openapi.yml
  format: yaml
  label: LoudCrowd Storefront Ambassador API
  slug: loudcrowd-storefrontambassador-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-storefrontambassador-api-openapi.yml
- filename: loudcrowd-storefrontfeeditems-api-openapi.yml
  format: yaml
  label: LoudCrowd Storefront Feed Items API
  slug: loudcrowd-storefrontfeeditems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-storefrontfeeditems-api-openapi.yml
- filename: loudcrowd-storefrontmediadetails-api-openapi.yml
  format: yaml
  label: LoudCrowd Storefront Media Details API
  slug: loudcrowd-storefrontmediadetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-storefrontmediadetails-api-openapi.yml
- filename: loudcrowd-storefrontproductdetails-api-openapi.yml
  format: yaml
  label: LoudCrowd Storefront Product Details API
  slug: loudcrowd-storefrontproductdetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-storefrontproductdetails-api-openapi.yml
- filename: loudcrowd-storefront-collections-api-openapi.yml
  format: yaml
  label: LoudCrowd Storefront Collections API
  slug: loudcrowd-storefront-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loudcrowd/openapi/loudcrowd-storefront-collections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: loudcrowd.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Feb 23 22:09:36 2027 GMT
  host: loudcrowd.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 21:46:44 2027 GMT
  host: docs.loudcrowd.com
  hsts: null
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
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: api.loudcrowd.com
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
name: LoudCrowd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoudCrowd, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LoudCrowd
provider_slug: loudcrowd
slug: loudcrowd-domain-security
source_filename: loudcrowd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loudcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:09:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.loudcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:46:44 2027 GMT\n  hsts: null\n- host: api.loudcrowd.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loudcrowd.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n\
  \  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loudcrowd/security/loudcrowd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Creator Marketing
- Influencer Marketing
- Affiliate Marketing
- E-Commerce
- Creator Commerce
- Attribution
- Social Commerce
- Shopify
- User Generated Content
- Commissions
- Retail
- Marketing
---
