---
api_specs:
- filename: sitesplaced-com-account-api-openapi.yml
  format: yaml
  label: SitesPlaced Account API
  slug: sitesplaced-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-account-api-openapi.yml
- filename: sitesplaced-com-checkout-api-openapi.yml
  format: yaml
  label: SitesPlaced Checkout API
  slug: sitesplaced-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-checkout-api-openapi.yml
- filename: sitesplaced-com-connection-api-openapi.yml
  format: yaml
  label: SitesPlaced Connection API
  slug: sitesplaced-com-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-connection-api-openapi.yml
- filename: sitesplaced-com-meta-api-openapi.yml
  format: yaml
  label: SitesPlaced Meta API
  slug: sitesplaced-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-meta-api-openapi.yml
- filename: sitesplaced-com-orders-api-openapi.yml
  format: yaml
  label: SitesPlaced Orders API
  slug: sitesplaced-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-orders-api-openapi.yml
- filename: sitesplaced-com-products-api-openapi.yml
  format: yaml
  label: SitesPlaced Products API
  slug: sitesplaced-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-products-api-openapi.yml
- filename: sitesplaced-com-tracking-api-openapi.yml
  format: yaml
  label: SitesPlaced Tracking API
  slug: sitesplaced-com-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-tracking-api-openapi.yml
- filename: sitesplaced-com-webhooks-api-openapi.yml
  format: yaml
  label: SitesPlaced Webhooks API
  slug: sitesplaced-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitesplaced-com/openapi/sitesplaced-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sitesplaced.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 13:03:45 2027 GMT
  host: sitesplaced.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SitesPlaced Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SitesPlaced, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: SitesPlaced
provider_slug: sitesplaced-com
slug: sitesplaced-com-domain-security
source_filename: sitesplaced-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sitesplaced.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sitesplaced.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sitesplaced-com/security/sitesplaced-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Website Builder
- Free Platform
- Small Business
- India
---
