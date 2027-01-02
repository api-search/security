---
api_specs:
- filename: pebl-benefits-api-openapi.yml
  format: yaml
  label: Pebl Benefits API
  slug: pebl-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-benefits-api-openapi.yml
- filename: pebl-compensation-api-openapi.yml
  format: yaml
  label: Pebl Compensation API
  slug: pebl-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-compensation-api-openapi.yml
- filename: pebl-employee-profile-api-openapi.yml
  format: yaml
  label: Pebl Employee Profile API
  slug: pebl-employee-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-employee-profile-api-openapi.yml
- filename: pebl-health-check-api-openapi.yml
  format: yaml
  label: Pebl Health Check API
  slug: pebl-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-health-check-api-openapi.yml
- filename: pebl-lead-generation-api-openapi.yml
  format: yaml
  label: Pebl Lead Generation API
  slug: pebl-lead-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-lead-generation-api-openapi.yml
- filename: pebl-offboarding-api-openapi.yml
  format: yaml
  label: Pebl Offboarding API
  slug: pebl-offboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offboarding-api-openapi.yml
- filename: pebl-offer-generation-api-openapi.yml
  format: yaml
  label: Pebl Offer Generation API
  slug: pebl-offer-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-offer-generation-api-openapi.yml
- filename: pebl-options-api-openapi.yml
  format: yaml
  label: Pebl Options API
  slug: pebl-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-options-api-openapi.yml
- filename: pebl-quote-generation-api-openapi.yml
  format: yaml
  label: Pebl Quote Generation API
  slug: pebl-quote-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-quote-generation-api-openapi.yml
- filename: pebl-time-off-api-openapi.yml
  format: yaml
  label: Pebl Time Off API
  slug: pebl-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pebl/openapi/pebl-time-off-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: hellopebl.com
  spf: true
hosts:
- cert_expires: Jan 23 07:17:52 2027 GMT
  host: hellopebl.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pebl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pebl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Pebl
provider_slug: pebl
slug: pebl-domain-security
source_filename: pebl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hellopebl.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:17:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hellopebl.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pebl/security/pebl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Human Resources
- Payroll
- Global Workforce
- Employer of Record
- Artificial Intelligence
---
