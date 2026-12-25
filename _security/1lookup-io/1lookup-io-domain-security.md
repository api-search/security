---
api_specs:
- filename: 1lookup-io-account-api-openapi.yml
  format: yaml
  label: 1Lookup Account API
  slug: 1lookup-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-account-api-openapi.yml
- filename: 1lookup-io-bulk-api-openapi.yml
  format: yaml
  label: 1Lookup Bulk API
  slug: 1lookup-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-bulk-api-openapi.yml
- filename: 1lookup-io-business-api-openapi.yml
  format: yaml
  label: 1Lookup Business API
  slug: 1lookup-io-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-business-api-openapi.yml
- filename: 1lookup-io-content-api-openapi.yml
  format: yaml
  label: 1Lookup Content API
  slug: 1lookup-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-content-api-openapi.yml
- filename: 1lookup-io-email-api-openapi.yml
  format: yaml
  label: 1Lookup Email API
  slug: 1lookup-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-email-api-openapi.yml
- filename: 1lookup-io-enrichment-api-openapi.yml
  format: yaml
  label: 1Lookup Enrichment API
  slug: 1lookup-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-enrichment-api-openapi.yml
- filename: 1lookup-io-ip-api-openapi.yml
  format: yaml
  label: 1Lookup IP API
  slug: 1lookup-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-ip-api-openapi.yml
- filename: 1lookup-io-monitoring-api-openapi.yml
  format: yaml
  label: 1Lookup Monitoring API
  slug: 1lookup-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-monitoring-api-openapi.yml
- filename: 1lookup-io-phone-api-openapi.yml
  format: yaml
  label: 1Lookup Phone API
  slug: 1lookup-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-phone-api-openapi.yml
- filename: 1lookup-io-seo-api-openapi.yml
  format: yaml
  label: 1Lookup SEO API
  slug: 1lookup-io-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-seo-api-openapi.yml
- filename: 1lookup-io-social-api-openapi.yml
  format: yaml
  label: 1Lookup Social API
  slug: 1lookup-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-social-api-openapi.yml
- filename: 1lookup-io-web-api-openapi.yml
  format: yaml
  label: 1Lookup Web API
  slug: 1lookup-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-web-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: 1lookup.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 20 07:24:03 2027 GMT
  host: www.1lookup.io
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
name: 1Lookup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1Lookup, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 1Lookup
provider_slug: 1lookup-io
slug: 1lookup-io-domain-security
source_filename: 1lookup-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.1lookup.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 07:24:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 1lookup.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1lookup-io/security/1lookup-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Phone Validation
- Email Verification
- IP Geolocation
- Data Enrichment
- HLR Lookup
- Fraud Prevention
- MCP
---
