---
api_specs:
- filename: privco-contact-api-openapi.yml
  format: yaml
  label: Privco Contact API
  slug: privco-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-contact-api-openapi.yml
- filename: privco-finance-api-openapi.yml
  format: yaml
  label: Privco Finance API
  slug: privco-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-finance-api-openapi.yml
- filename: privco-identification-api-openapi.yml
  format: yaml
  label: Privco Identification API
  slug: privco-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-identification-api-openapi.yml
- filename: privco-m-a-deals-api-openapi.yml
  format: yaml
  label: Privco M&A Deals API
  slug: privco-m-a-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-m-a-deals-api-openapi.yml
- filename: privco-people-api-openapi.yml
  format: yaml
  label: Privco People API
  slug: privco-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-people-api-openapi.yml
- filename: privco-profile-api-openapi.yml
  format: yaml
  label: Privco Profile API
  slug: privco-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-profile-api-openapi.yml
- filename: privco-retirement-plans-api-openapi.yml
  format: yaml
  label: Privco Retirement plans API
  slug: privco-retirement-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-retirement-plans-api-openapi.yml
- filename: privco-search-api-openapi.yml
  format: yaml
  label: Privco Search API
  slug: privco-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-search-api-openapi.yml
- filename: privco-usage-logging-api-openapi.yml
  format: yaml
  label: Privco Usage & Logging API
  slug: privco-usage-logging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-usage-logging-api-openapi.yml
- filename: privco-vc-deals-api-openapi.yml
  format: yaml
  label: Privco VC Deals API
  slug: privco-vc-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/privco/openapi/privco-vc-deals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: privco.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 19 19:07:11 2027 GMT
  host: www.privco.com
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
name: Privco Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Privco, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Privco
provider_slug: privco
slug: privco-domain-security
source_filename: privco-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.privco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: privco.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/privco/security/privco-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Data
- Private Companies
- Data Analytics
- Business Intelligence
---
