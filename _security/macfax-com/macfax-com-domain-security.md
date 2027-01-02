---
api_specs:
- filename: macfax-com-alerts-api-openapi.yml
  format: yaml
  label: Macfax Alerts API
  slug: macfax-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-alerts-api-openapi.yml
- filename: macfax-com-briefs-api-openapi.yml
  format: yaml
  label: Macfax Briefs API
  slug: macfax-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-briefs-api-openapi.yml
- filename: macfax-com-check-listing-api-openapi.yml
  format: yaml
  label: Macfax Check Listing API
  slug: macfax-com-check-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-check-listing-api-openapi.yml
- filename: macfax-com-configs-api-openapi.yml
  format: yaml
  label: Macfax Configs API
  slug: macfax-com-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-configs-api-openapi.yml
- filename: macfax-com-keys-api-openapi.yml
  format: yaml
  label: Macfax Keys API
  slug: macfax-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-keys-api-openapi.yml
- filename: macfax-com-limits-api-openapi.yml
  format: yaml
  label: Macfax Limits API
  slug: macfax-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-limits-api-openapi.yml
- filename: macfax-com-listings-api-openapi.yml
  format: yaml
  label: Macfax Listings API
  slug: macfax-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-listings-api-openapi.yml
- filename: macfax-com-lookup-api-openapi.yml
  format: yaml
  label: Macfax Lookup API
  slug: macfax-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-lookup-api-openapi.yml
- filename: macfax-com-market-api-openapi.yml
  format: yaml
  label: Macfax Market API
  slug: macfax-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-market-api-openapi.yml
- filename: macfax-com-price-stats-api-openapi.yml
  format: yaml
  label: Macfax Price Stats API
  slug: macfax-com-price-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-price-stats-api-openapi.yml
- filename: macfax-com-reports-api-openapi.yml
  format: yaml
  label: Macfax Reports API
  slug: macfax-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/macfax-com/openapi/macfax-com-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: macfax.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 17:59:00 2027 GMT
  host: macfax.com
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
name: Macfax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Macfax, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Macfax
provider_slug: macfax-com
slug: macfax-com-domain-security
source_filename: macfax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: macfax.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:59:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: macfax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/macfax-com/security/macfax-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apple
- Serial Lookup
- Device Verification
- Marketplace
- E-Commerce
---
