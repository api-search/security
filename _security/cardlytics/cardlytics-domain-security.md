---
api_specs:
- filename: cardlytics-ads-api-openapi.yml
  format: yaml
  label: Cardlytics Ads API
  slug: cardlytics-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-ads-api-openapi.yml
- filename: cardlytics-ads-controller-api-openapi.yml
  format: yaml
  label: Cardlytics Ads Controller API
  slug: cardlytics-ads-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-ads-controller-api-openapi.yml
- filename: cardlytics-audiencereach-api-openapi.yml
  format: yaml
  label: Cardlytics Audience Reach API
  slug: cardlytics-audiencereach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-audiencereach-api-openapi.yml
- filename: cardlytics-audiences-api-openapi.yml
  format: yaml
  label: Cardlytics Audiences API
  slug: cardlytics-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-audiences-api-openapi.yml
- filename: cardlytics-authentication-api-openapi.yml
  format: yaml
  label: Cardlytics Authentication API
  slug: cardlytics-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-authentication-api-openapi.yml
- filename: cardlytics-campaigns-api-openapi.yml
  format: yaml
  label: Cardlytics Campaigns API
  slug: cardlytics-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-campaigns-api-openapi.yml
- filename: cardlytics-customer-controller-api-openapi.yml
  format: yaml
  label: Cardlytics Customer Controller API
  slug: cardlytics-customer-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-customer-controller-api-openapi.yml
- filename: cardlytics-geo-api-openapi.yml
  format: yaml
  label: Cardlytics Geo API
  slug: cardlytics-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-geo-api-openapi.yml
- filename: cardlytics-merchants-api-openapi.yml
  format: yaml
  label: Cardlytics Merchants API
  slug: cardlytics-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-merchants-api-openapi.yml
- filename: cardlytics-offers-api-openapi.yml
  format: yaml
  label: Cardlytics Offers API
  slug: cardlytics-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-offers-api-openapi.yml
- filename: cardlytics-pricingmodels-api-openapi.yml
  format: yaml
  label: Cardlytics Pricing Models API
  slug: cardlytics-pricingmodels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-pricingmodels-api-openapi.yml
- filename: cardlytics-redemptions-api-openapi.yml
  format: yaml
  label: Cardlytics Redemptions API
  slug: cardlytics-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-redemptions-api-openapi.yml
- filename: cardlytics-reports-api-openapi.yml
  format: yaml
  label: Cardlytics Reports API
  slug: cardlytics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-reports-api-openapi.yml
- filename: cardlytics-rewards-api-openapi.yml
  format: yaml
  label: Cardlytics Rewards API
  slug: cardlytics-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-rewards-api-openapi.yml
- filename: cardlytics-session-controller-api-openapi.yml
  format: yaml
  label: Cardlytics Session Controller API
  slug: cardlytics-session-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-session-controller-api-openapi.yml
- filename: cardlytics-ad-groups-api-openapi.yml
  format: yaml
  label: Cardlytics Ad Groups API
  slug: cardlytics-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-ad-groups-api-openapi.yml
- filename: cardlytics-audit-logs-api-openapi.yml
  format: yaml
  label: Cardlytics Audit Logs API
  slug: cardlytics-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-audit-logs-api-openapi.yml
- filename: cardlytics-purchase-categories-api-openapi.yml
  format: yaml
  label: Cardlytics Purchase Categories API
  slug: cardlytics-purchase-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cardlytics/openapi/cardlytics-purchase-categories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "trust-provider.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cardlytics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 22 15:58:55 2027 GMT
  host: www.cardlytics.com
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
- cert_expires: Mar  4 02:11:05 2027 GMT
  host: platform.cardlytics.com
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
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.cardlytics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cardlytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cardlytics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cardlytics
provider_slug: cardlytics
slug: cardlytics-domain-security
source_filename: cardlytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cardlytics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.cardlytics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:11:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cardlytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cardlytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"amazon.com\"\n  - 0 issuewild \"trust-provider.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cardlytics/security/cardlytics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Commerce Media
- Card-Linked Offers
- Purchase Intelligence
- Financial Services
- Loyalty and Rewards
- Marketing
- Banking
- Retail Media
- Attribution
- Offers
---
