---
api_specs:
- filename: revenuecat-apps-api-openapi.yml
  format: yaml
  label: RevenueCat Apps API
  slug: revenuecat-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-apps-api-openapi.yml
- filename: revenuecat-customers-api-openapi.yml
  format: yaml
  label: RevenueCat Customers API
  slug: revenuecat-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-customers-api-openapi.yml
- filename: revenuecat-entitlements-v1-api-openapi.yml
  format: yaml
  label: RevenueCat Entitlements (v1) API
  slug: revenuecat-entitlements-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-entitlements-v1-api-openapi.yml
- filename: revenuecat-entitlements-v2-api-openapi.yml
  format: yaml
  label: RevenueCat Entitlements (v2) API
  slug: revenuecat-entitlements-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-entitlements-v2-api-openapi.yml
- filename: revenuecat-offerings-v1-api-openapi.yml
  format: yaml
  label: RevenueCat Offerings (v1) API
  slug: revenuecat-offerings-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-offerings-v1-api-openapi.yml
- filename: revenuecat-offerings-v2-api-openapi.yml
  format: yaml
  label: RevenueCat Offerings (v2) API
  slug: revenuecat-offerings-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-offerings-v2-api-openapi.yml
- filename: revenuecat-packages-api-openapi.yml
  format: yaml
  label: RevenueCat Packages API
  slug: revenuecat-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-packages-api-openapi.yml
- filename: revenuecat-products-api-openapi.yml
  format: yaml
  label: RevenueCat Products API
  slug: revenuecat-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-products-api-openapi.yml
- filename: revenuecat-projects-api-openapi.yml
  format: yaml
  label: RevenueCat Projects API
  slug: revenuecat-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-projects-api-openapi.yml
- filename: revenuecat-purchases-api-openapi.yml
  format: yaml
  label: RevenueCat Purchases API
  slug: revenuecat-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-purchases-api-openapi.yml
- filename: revenuecat-subscribers-api-openapi.yml
  format: yaml
  label: RevenueCat Subscribers API
  slug: revenuecat-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revenuecat/openapi/revenuecat-subscribers-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: revenuecat.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - google
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 13 03:01:30 2027 GMT
  host: www.revenuecat.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.revenuecat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RevenueCat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RevenueCat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RevenueCat
provider_slug: revenuecat
slug: revenuecat-domain-security
source_filename: revenuecat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.revenuecat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:01:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.revenuecat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: revenuecat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - google\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revenuecat/security/revenuecat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription
- In-App Purchases
- Billing
- Mobile
- Entitlements
---
