---
api_specs:
- filename: famous-internal-api-openapi.yml
  format: yaml
  label: Famous Internal API
  slug: famous-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-internal-api-openapi.yml
- filename: famous-seller-api-openapi.yml
  format: yaml
  label: Famous Seller API
  slug: famous-seller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-seller-api-openapi.yml
- filename: famous-auth-tokens-api-openapi.yml
  format: yaml
  label: Famous Auth Tokens API
  slug: famous-auth-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-auth-tokens-api-openapi.yml
- filename: famous-campaigns-api-openapi.yml
  format: yaml
  label: Famous Campaigns API
  slug: famous-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-campaigns-api-openapi.yml
- filename: famous-categories-api-openapi.yml
  format: yaml
  label: Famous Categories API
  slug: famous-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-categories-api-openapi.yml
- filename: famous-recommenders-api-openapi.yml
  format: yaml
  label: Famous Recommenders API
  slug: famous-recommenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-recommenders-api-openapi.yml
- filename: famous-rush-prices-api-openapi.yml
  format: yaml
  label: Famous Rush Prices API
  slug: famous-rush-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-rush-prices-api-openapi.yml
- filename: famous-search-suggestions-api-openapi.yml
  format: yaml
  label: Famous Search Suggestions API
  slug: famous-search-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-search-suggestions-api-openapi.yml
- filename: famous-users-api-openapi.yml
  format: yaml
  label: Famous Users API
  slug: famous-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/famous/openapi/famous-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amaze.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: teespring.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 23:09:33 2027 GMT
  host: amaze.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 22:22:59 2027 GMT
  host: api.teespring.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Famous Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Famous, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Famous
provider_slug: famous
slug: famous-domain-security
source_filename: famous-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: amaze.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:09:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.teespring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:22:59 2027 GMT\n  hsts: false\ndomains:\n- domain: amaze.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: teespring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/famous/security/famous-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Creator Economy
- Commerce
- Live Shopping
- Media
- E-Commerce
- Marketing
- Print on Demand
- Merchandise
- Storefront
- Order
- Payouts
---
