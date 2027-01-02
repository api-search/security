---
api_specs:
- filename: immowelt-getexportstatus-api-openapi.yml
  format: yaml
  label: Immowelt Get Export Status API
  slug: immowelt-getexportstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-getexportstatus-api-openapi.yml
- filename: immowelt-health-api-openapi.yml
  format: yaml
  label: Immowelt Health API
  slug: immowelt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-health-api-openapi.yml
- filename: immowelt-lead-api-openapi.yml
  format: yaml
  label: Immowelt Lead API
  slug: immowelt-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-lead-api-openapi.yml
- filename: immowelt-leads-api-openapi.yml
  format: yaml
  label: Immowelt Leads API
  slug: immowelt-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-leads-api-openapi.yml
- filename: immowelt-listing-api-openapi.yml
  format: yaml
  label: Immowelt Listing API
  slug: immowelt-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-listing-api-openapi.yml
- filename: immowelt-media-api-openapi.yml
  format: yaml
  label: Immowelt Media API
  slug: immowelt-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-media-api-openapi.yml
- filename: immowelt-project-api-openapi.yml
  format: yaml
  label: Immowelt Project API
  slug: immowelt-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-project-api-openapi.yml
- filename: immowelt-requestlistingsexport-api-openapi.yml
  format: yaml
  label: Immowelt Request Listings Export API
  slug: immowelt-requestlistingsexport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-requestlistingsexport-api-openapi.yml
- filename: immowelt-webhook-api-openapi.yml
  format: yaml
  label: Immowelt Webhook API
  slug: immowelt-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-webhook-api-openapi.yml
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
  domain: immowelt.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - miro
hosts:
- cert_expires: May 21 10:27:43 2027 GMT
  host: immowelt.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: www.developers.immowelt.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: apim.immowelt.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Immowelt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immowelt, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Immowelt
provider_slug: immowelt
slug: immowelt-domain-security
source_filename: immowelt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immowelt.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 10:27:43 2027 GMT\n  hsts: null\n- host: www.developers.immowelt.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apim.immowelt.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: immowelt.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n   \
  \ published: false\n"
source_yaml_url: https://artifacts.apis.io/immowelt/security/immowelt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Marketplace
- Germany
- Austria
- Property Listings
---
