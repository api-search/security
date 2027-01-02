---
api_specs:
- filename: tapfiliate-affiliate-groups-api-openapi.yml
  format: yaml
  label: Tapfiliate Affiliate Groups API
  slug: tapfiliate-affiliate-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-affiliate-groups-api-openapi.yml
- filename: tapfiliate-affiliate-prospects-api-openapi.yml
  format: yaml
  label: Tapfiliate Affiliate Prospects API
  slug: tapfiliate-affiliate-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-affiliate-prospects-api-openapi.yml
- filename: tapfiliate-affiliates-api-openapi.yml
  format: yaml
  label: Tapfiliate Affiliates API
  slug: tapfiliate-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-affiliates-api-openapi.yml
- filename: tapfiliate-balances-api-openapi.yml
  format: yaml
  label: Tapfiliate Balances API
  slug: tapfiliate-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-balances-api-openapi.yml
- filename: tapfiliate-clicks-api-openapi.yml
  format: yaml
  label: Tapfiliate Clicks API
  slug: tapfiliate-clicks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-clicks-api-openapi.yml
- filename: tapfiliate-commissions-api-openapi.yml
  format: yaml
  label: Tapfiliate Commissions API
  slug: tapfiliate-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-commissions-api-openapi.yml
- filename: tapfiliate-conversions-api-openapi.yml
  format: yaml
  label: Tapfiliate Conversions API
  slug: tapfiliate-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-conversions-api-openapi.yml
- filename: tapfiliate-customers-api-openapi.yml
  format: yaml
  label: Tapfiliate Customers API
  slug: tapfiliate-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-customers-api-openapi.yml
- filename: tapfiliate-payments-api-openapi.yml
  format: yaml
  label: Tapfiliate Payments API
  slug: tapfiliate-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-payments-api-openapi.yml
- filename: tapfiliate-programs-api-openapi.yml
  format: yaml
  label: Tapfiliate Programs API
  slug: tapfiliate-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tapfiliate/openapi/tapfiliate-programs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tapfiliate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: tapfiliate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: api.tapfiliate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 16 23:59:59 2027 GMT
  host: mcp.tapfiliate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tapfiliate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tapfiliate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tapfiliate
provider_slug: tapfiliate
slug: tapfiliate-domain-security
source_filename: tapfiliate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tapfiliate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tapfiliate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\n- host: mcp.tapfiliate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tapfiliate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tapfiliate/security/tapfiliate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Affiliate Marketing
- Affiliate Tracking
- Commission Management
- Conversion Tracking
- Partner Programs
- Referral Programs
- Influencer Marketing
---
