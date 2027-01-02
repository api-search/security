---
api_specs:
- filename: cj-affiliate.postman_collection.json
  format: json
  label: CJ Commission Detail API
  slug: cj-affiliate-commission-detail-api
  spec_type: Postman
  url: https://artifacts.apis.io/cj-affiliate/collections/cj-affiliate.postman_collection.json
- filename: cj-affiliate-ads-asyncapi.yml
  format: yaml
  label: CJ Product Search API
  slug: cj-affiliate-product-search-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/cj-affiliate/asyncapi/cj-affiliate-ads-asyncapi.yml
- filename: cj-affiliate-advertiser-lookup-api-openapi.yml
  format: yaml
  label: CJ Affiliate Advertiser Lookup API
  slug: cj-affiliate-advertiser-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-advertiser-lookup-api-openapi.yml
- filename: cj-affiliate-link-search-api-openapi.yml
  format: yaml
  label: CJ Affiliate Link Search API
  slug: cj-affiliate-link-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-link-search-api-openapi.yml
- filename: cj-affiliate-publisher-lookup-api-openapi.yml
  format: yaml
  label: CJ Affiliate Publisher Lookup API
  slug: cj-affiliate-publisher-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-publisher-lookup-api-openapi.yml
- filename: cj-affiliate-click-events-api-openapi.yml
  format: yaml
  label: CJ Affiliate Click Events API
  slug: cj-affiliate-click-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-click-events-api-openapi.yml
- filename: cj-affiliate-publisher-tracking-api-openapi.yml
  format: yaml
  label: CJ Affiliate Publisher Tracking API
  slug: cj-affiliate-publisher-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-publisher-tracking-api-openapi.yml
- filename: cj-affiliate-commission-detail-legacy-api-openapi.yml
  format: yaml
  label: CJ Affiliate Commission Detail API (Legacy)
  slug: cj-affiliate-commission-detail-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cj-affiliate/openapi/cj-affiliate-commission-detail-legacy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "globalsign.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "awstrust.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cj.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 07:48:01 2027 GMT
  host: www.cj.com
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
- cert_expires: Jun  7 18:10:02 2027 GMT
  host: developers.cj.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 01:03:14 2027 GMT
  host: commissions.api.cj.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CJ Affiliate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CJ Affiliate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CJ Affiliate
provider_slug: cj-affiliate
slug: cj-affiliate-domain-security
source_filename: cj-affiliate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cj.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 07:48:01 2027 GMT\n  hsts: null\n- host: developers.cj.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 18:10:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: commissions.api.cj.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 28 01:03:14 2027 GMT\n  hsts: null\ndomains:\n- domain: cj.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cj-affiliate/security/cj-affiliate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliate Marketing
- Affiliate Network
- Commissions
- Product Search
- Publishers
- Advertisers
- GraphQL
- E-Commerce
- Product Feeds
- Conversion Tracking
- Attribution
- Performance Marketing
- Retail
- Coupons
---
