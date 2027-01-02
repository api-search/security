---
api_specs:
- filename: codev-auth-api-openapi.yml
  format: yaml
  label: Codev Auth API
  slug: codev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-auth-api-openapi.yml
- filename: codev-campaigns-api-openapi.yml
  format: yaml
  label: Codev Campaigns API
  slug: codev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-campaigns-api-openapi.yml
- filename: codev-companies-api-openapi.yml
  format: yaml
  label: Codev Companies API
  slug: codev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-companies-api-openapi.yml
- filename: codev-coverage-api-openapi.yml
  format: yaml
  label: Codev Coverage API
  slug: codev-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-coverage-api-openapi.yml
- filename: codev-credits-api-openapi.yml
  format: yaml
  label: Codev Credits API
  slug: codev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-credits-api-openapi.yml
- filename: codev-email-api-api-openapi.yml
  format: yaml
  label: Codev Email API
  slug: codev-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-email-api-api-openapi.yml
- filename: codev-health-api-openapi.yml
  format: yaml
  label: Codev Health API
  slug: codev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-health-api-openapi.yml
- filename: codev-instantly-api-openapi.yml
  format: yaml
  label: Codev Instantly API
  slug: codev-instantly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-instantly-api-openapi.yml
- filename: codev-leads-api-openapi.yml
  format: yaml
  label: Codev Leads API
  slug: codev-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-leads-api-openapi.yml
- filename: codev-lookups-api-openapi.yml
  format: yaml
  label: Codev Lookups API
  slug: codev-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-lookups-api-openapi.yml
- filename: codev-projects-api-openapi.yml
  format: yaml
  label: Codev Projects API
  slug: codev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-projects-api-openapi.yml
- filename: codev-users-api-openapi.yml
  format: yaml
  label: Codev Users API
  slug: codev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codev/openapi/codev-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: co.dev
  spf: true
hosts:
- cert_expires: Feb 18 04:43:53 2027 GMT
  host: co.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Codev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Codev
provider_slug: codev
slug: codev-domain-security
source_filename: codev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: co.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: co.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codev/security/codev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
