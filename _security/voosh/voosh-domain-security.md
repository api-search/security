---
api_specs:
- filename: voosh-dispute-manager-api-api-openapi.yml
  format: yaml
  label: Voosh Dispute Manager API
  slug: voosh-dispute-manager-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-dispute-manager-api-api-openapi.yml
- filename: voosh-financial-reconciliation-api-api-openapi.yml
  format: yaml
  label: Voosh Financial Reconciliation API
  slug: voosh-financial-reconciliation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-financial-reconciliation-api-api-openapi.yml
- filename: voosh-orders-api-api-openapi.yml
  format: yaml
  label: Voosh Orders API
  slug: voosh-orders-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-orders-api-api-openapi.yml
- filename: voosh-partner-authentication-api-openapi.yml
  format: yaml
  label: Voosh Partner Authentication API
  slug: voosh-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-partner-authentication-api-openapi.yml
- filename: voosh-restaurant-details-api-api-openapi.yml
  format: yaml
  label: Voosh Restaurant Details API
  slug: voosh-restaurant-details-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-restaurant-details-api-api-openapi.yml
- filename: voosh-reviews-api-api-openapi.yml
  format: yaml
  label: Voosh Reviews API
  slug: voosh-reviews-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voosh/openapi/voosh-reviews-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voosh.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 14:54:36 2027 GMT
  host: voosh.ai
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
name: Voosh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Voosh, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Voosh
provider_slug: voosh
slug: voosh-domain-security
source_filename: voosh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voosh.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:54:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voosh.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voosh/security/voosh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurant
- Food Delivery
- Disputes
- Reviews
- Financial Reconciliation
- Order
- Partner API
---
