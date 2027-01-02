---
api_specs:
- filename: dub-analytics-api-openapi.yml
  format: yaml
  label: Dub Analytics API
  slug: dub-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-analytics-api-openapi.yml
- filename: dub-bounties-api-openapi.yml
  format: yaml
  label: Dub Bounties API
  slug: dub-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-bounties-api-openapi.yml
- filename: dub-commissions-api-openapi.yml
  format: yaml
  label: Dub Commissions API
  slug: dub-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-commissions-api-openapi.yml
- filename: dub-customers-api-openapi.yml
  format: yaml
  label: Dub Customers API
  slug: dub-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-customers-api-openapi.yml
- filename: dub-domains-api-openapi.yml
  format: yaml
  label: Dub Domains API
  slug: dub-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-domains-api-openapi.yml
- filename: dub-embed-tokens-api-openapi.yml
  format: yaml
  label: Dub Embed Tokens API
  slug: dub-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-embed-tokens-api-openapi.yml
- filename: dub-events-api-openapi.yml
  format: yaml
  label: Dub Events API
  slug: dub-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-events-api-openapi.yml
- filename: dub-folders-api-openapi.yml
  format: yaml
  label: Dub Folders API
  slug: dub-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-folders-api-openapi.yml
- filename: dub-links-api-openapi.yml
  format: yaml
  label: Dub Links API
  slug: dub-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-links-api-openapi.yml
- filename: dub-partners-api-openapi.yml
  format: yaml
  label: Dub Partners API
  slug: dub-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-partners-api-openapi.yml
- filename: dub-payouts-api-openapi.yml
  format: yaml
  label: Dub Payouts API
  slug: dub-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-payouts-api-openapi.yml
- filename: dub-qr-codes-api-openapi.yml
  format: yaml
  label: Dub QR Codes API
  slug: dub-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-qr-codes-api-openapi.yml
- filename: dub-tags-api-openapi.yml
  format: yaml
  label: Dub Tags API
  slug: dub-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-tags-api-openapi.yml
- filename: dub-track-api-openapi.yml
  format: yaml
  label: Dub Track API
  slug: dub-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-track-api-openapi.yml
- filename: dub-discount-codes-api-openapi.yml
  format: yaml
  label: Dub Discount Codes API
  slug: dub-discount-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-discount-codes-api-openapi.yml
- filename: dub-program-applications-api-openapi.yml
  format: yaml
  label: Dub Program Applications API
  slug: dub-program-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dub/openapi/dub-program-applications-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dub.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Jan 25 15:00:33 2027 GMT
  host: dub.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 15:00:33 2027 GMT
  host: api.dub.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dub
provider_slug: dub
slug: dub-domain-security
source_filename: dub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dub.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dub.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dub.co\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dub/security/dub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Link Management
- URL Shorteners
- Analytics
- Conversion Tracking
- Affiliate Programs
- Open Source
---
