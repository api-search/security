---
api_specs:
- filename: cheapest-domains-availability-api-openapi.yml
  format: yaml
  label: Cheapest Domains Availability API
  slug: cheapest-domains-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-availability-api-openapi.yml
- filename: cheapest-domains-availability-batch-api-openapi.yml
  format: yaml
  label: Cheapest Domains Availability Batch API
  slug: cheapest-domains-availability-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-availability-batch-api-openapi.yml
- filename: cheapest-domains-cheapest-domains-public-api-api-openapi.yml
  format: yaml
  label: Cheapest Domains Cheapest Domains Public API
  slug: cheapest-domains-cheapest-domains-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-cheapest-domains-public-api-api-openapi.yml
- filename: cheapest-domains-estimate-api-openapi.yml
  format: yaml
  label: Cheapest Domains Estimate API
  slug: cheapest-domains-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-estimate-api-openapi.yml
- filename: cheapest-domains-health-api-openapi.yml
  format: yaml
  label: Cheapest Domains Health API
  slug: cheapest-domains-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-health-api-openapi.yml
- filename: cheapest-domains-name-comparison-api-openapi.yml
  format: yaml
  label: Cheapest Domains Name Comparison API
  slug: cheapest-domains-name-comparison-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-name-comparison-api-openapi.yml
- filename: cheapest-domains-name-finder-api-openapi.yml
  format: yaml
  label: Cheapest Domains Name Finder API
  slug: cheapest-domains-name-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-name-finder-api-openapi.yml
- filename: cheapest-domains-naming-guide-api-openapi.yml
  format: yaml
  label: Cheapest Domains Naming Guide API
  slug: cheapest-domains-naming-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-naming-guide-api-openapi.yml
- filename: cheapest-domains-popularity-api-openapi.yml
  format: yaml
  label: Cheapest Domains Popularity API
  slug: cheapest-domains-popularity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-popularity-api-openapi.yml
- filename: cheapest-domains-prices-api-openapi.yml
  format: yaml
  label: Cheapest Domains Prices API
  slug: cheapest-domains-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-prices-api-openapi.yml
- filename: cheapest-domains-registrar-link-api-openapi.yml
  format: yaml
  label: Cheapest Domains Registrar Link API
  slug: cheapest-domains-registrar-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-registrar-link-api-openapi.yml
- filename: cheapest-domains-registrars-api-openapi.yml
  format: yaml
  label: Cheapest Domains Registrars API
  slug: cheapest-domains-registrars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-registrars-api-openapi.yml
- filename: cheapest-domains-tlds-api-openapi.yml
  format: yaml
  label: Cheapest Domains Tlds API
  slug: cheapest-domains-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cheapest-domains/openapi/cheapest-domains-tlds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cheapest.domains
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 14:30:13 2027 GMT
  host: cheapest.domains
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 14:30:13 2027 GMT
  host: www.cheapest.domains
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
name: Cheapest Domains Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cheapest Domains, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cheapest Domains
provider_slug: cheapest-domains
slug: cheapest-domains-domain-security
source_filename: cheapest-domains-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cheapest.domains\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:30:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.cheapest.domains\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:30:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cheapest.domains\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cheapest-domains/security/cheapest-domains-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Domain Registration
- Price Comparison
- Domain Search
- API Tools
---
