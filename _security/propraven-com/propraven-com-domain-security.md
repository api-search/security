---
api_specs:
- filename: propraven-com-account-api-openapi.yml
  format: yaml
  label: propraven-com Account API
  slug: propraven-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-account-api-openapi.yml
- filename: propraven-com-coverage-api-openapi.yml
  format: yaml
  label: propraven-com Coverage API
  slug: propraven-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-coverage-api-openapi.yml
- filename: propraven-com-credits-api-openapi.yml
  format: yaml
  label: propraven-com Credits API
  slug: propraven-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-credits-api-openapi.yml
- filename: propraven-com-deals-api-openapi.yml
  format: yaml
  label: propraven-com Deals API
  slug: propraven-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-deals-api-openapi.yml
- filename: propraven-com-distribution-api-openapi.yml
  format: yaml
  label: propraven-com Distribution API
  slug: propraven-com-distribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-distribution-api-openapi.yml
- filename: propraven-com-leads-api-openapi.yml
  format: yaml
  label: propraven-com Leads API
  slug: propraven-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-leads-api-openapi.yml
- filename: propraven-com-market-api-openapi.yml
  format: yaml
  label: propraven-com Market API
  slug: propraven-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-market-api-openapi.yml
- filename: propraven-com-owners-api-openapi.yml
  format: yaml
  label: propraven-com Owners API
  slug: propraven-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-owners-api-openapi.yml
- filename: propraven-com-parcels-api-openapi.yml
  format: yaml
  label: propraven-com Parcels API
  slug: propraven-com-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-parcels-api-openapi.yml
- filename: propraven-com-property-intelligence-api-openapi.yml
  format: yaml
  label: propraven-com Property Intelligence API
  slug: propraven-com-property-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-property-intelligence-api-openapi.yml
- filename: propraven-com-search-api-openapi.yml
  format: yaml
  label: propraven-com Search API
  slug: propraven-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-search-api-openapi.yml
- filename: propraven-com-storefront-api-openapi.yml
  format: yaml
  label: propraven-com Storefront API
  slug: propraven-com-storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-storefront-api-openapi.yml
- filename: propraven-com-verify-api-openapi.yml
  format: yaml
  label: propraven-com Verify API
  slug: propraven-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-verify-api-openapi.yml
- filename: propraven-com-watch-api-openapi.yml
  format: yaml
  label: propraven-com Watch API
  slug: propraven-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-watch-api-openapi.yml
- filename: propraven-com-webhooks-api-openapi.yml
  format: yaml
  label: propraven-com Webhooks API
  slug: propraven-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-webhooks-api-openapi.yml
- filename: propraven-com-zoning-api-openapi.yml
  format: yaml
  label: propraven-com Zoning API
  slug: propraven-com-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propraven-com/openapi/propraven-com-zoning-api-openapi.yml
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
  domain: propraven.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 02:29:34 2027 GMT
  host: propraven.com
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
name: propraven-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for propraven-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: propraven-com
provider_slug: propraven-com
slug: propraven-com-domain-security
source_filename: propraven-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: propraven.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:29:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: propraven.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propraven-com/security/propraven-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Data
- Property Intelligence
- US
---
