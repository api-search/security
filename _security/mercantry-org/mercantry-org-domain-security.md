---
api_specs:
- filename: mercantry-org-bookings-api-openapi.yml
  format: yaml
  label: Mercantry Bookings API
  slug: mercantry-org-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-bookings-api-openapi.yml
- filename: mercantry-org-export-api-openapi.yml
  format: yaml
  label: Mercantry Export API
  slug: mercantry-org-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-export-api-openapi.yml
- filename: mercantry-org-healthz-api-openapi.yml
  format: yaml
  label: Mercantry Healthz API
  slug: mercantry-org-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-healthz-api-openapi.yml
- filename: mercantry-org-keys-api-openapi.yml
  format: yaml
  label: Mercantry Keys API
  slug: mercantry-org-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-keys-api-openapi.yml
- filename: mercantry-org-merchants-api-openapi.yml
  format: yaml
  label: Mercantry Merchants API
  slug: mercantry-org-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-merchants-api-openapi.yml
- filename: mercantry-org-meta-api-openapi.yml
  format: yaml
  label: Mercantry Meta API
  slug: mercantry-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-meta-api-openapi.yml
- filename: mercantry-org-stats-api-openapi.yml
  format: yaml
  label: Mercantry Stats API
  slug: mercantry-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-stats-api-openapi.yml
- filename: mercantry-org-well-known-api-openapi.yml
  format: yaml
  label: Mercantry .well Known API
  slug: mercantry-org-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mercantry-org/openapi/mercantry-org-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mercantry.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 11:39:07 2027 GMT
  host: mercantry.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mercantry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mercantry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mercantry
provider_slug: mercantry-org
slug: mercantry-org-domain-security
source_filename: mercantry-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mercantry.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:39:07 2027 GMT\n  hsts: false\ndomains:\n- domain: mercantry.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mercantry-org/security/mercantry-org-domain-security.yml
summary_line: TLSv1.3
tags:
- Commerce Registry
- AI Agents
- Merchant Data
- Booking Fulfillment
- Open Data
---
