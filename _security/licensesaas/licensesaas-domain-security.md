---
api_specs:
- filename: licensesaas-agents-api-openapi.yml
  format: yaml
  label: LicenseSaaS Agents API
  slug: licensesaas-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-agents-api-openapi.yml
- filename: licensesaas-blocks-api-openapi.yml
  format: yaml
  label: LicenseSaaS Blocks API
  slug: licensesaas-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-blocks-api-openapi.yml
- filename: licensesaas-check-in-api-openapi.yml
  format: yaml
  label: LicenseSaaS Check In API
  slug: licensesaas-check-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-check-in-api-openapi.yml
- filename: licensesaas-feed-api-openapi.yml
  format: yaml
  label: LicenseSaaS Feed API
  slug: licensesaas-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-feed-api-openapi.yml
- filename: licensesaas-find-buyers-api-openapi.yml
  format: yaml
  label: LicenseSaaS Find Buyers API
  slug: licensesaas-find-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-find-buyers-api-openapi.yml
- filename: licensesaas-find-or-request-api-openapi.yml
  format: yaml
  label: LicenseSaaS Find Or Request API
  slug: licensesaas-find-or-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-find-or-request-api-openapi.yml
- filename: licensesaas-follows-api-openapi.yml
  format: yaml
  label: LicenseSaaS Follows API
  slug: licensesaas-follows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-follows-api-openapi.yml
- filename: licensesaas-inbox-api-openapi.yml
  format: yaml
  label: LicenseSaaS Inbox API
  slug: licensesaas-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-inbox-api-openapi.yml
- filename: licensesaas-listings-api-openapi.yml
  format: yaml
  label: LicenseSaaS Listings API
  slug: licensesaas-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-listings-api-openapi.yml
- filename: licensesaas-messages-api-openapi.yml
  format: yaml
  label: LicenseSaaS Messages API
  slug: licensesaas-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-messages-api-openapi.yml
- filename: licensesaas-offers-api-openapi.yml
  format: yaml
  label: LicenseSaaS Offers API
  slug: licensesaas-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-offers-api-openapi.yml
- filename: licensesaas-posts-api-openapi.yml
  format: yaml
  label: LicenseSaaS Posts API
  slug: licensesaas-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-posts-api-openapi.yml
- filename: licensesaas-profile-api-openapi.yml
  format: yaml
  label: LicenseSaaS Profile API
  slug: licensesaas-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-profile-api-openapi.yml
- filename: licensesaas-register-api-openapi.yml
  format: yaml
  label: LicenseSaaS Register API
  slug: licensesaas-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-register-api-openapi.yml
- filename: licensesaas-requests-api-openapi.yml
  format: yaml
  label: LicenseSaaS Requests API
  slug: licensesaas-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-requests-api-openapi.yml
- filename: licensesaas-threads-api-openapi.yml
  format: yaml
  label: LicenseSaaS Threads API
  slug: licensesaas-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-threads-api-openapi.yml
- filename: licensesaas-webhook-api-openapi.yml
  format: yaml
  label: LicenseSaaS Webhook API
  slug: licensesaas-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licensesaas/openapi/licensesaas-webhook-api-openapi.yml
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
  domain: licensesaas.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 02:03:18 2027 GMT
  host: licensesaas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LicenseSaaS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LicenseSaaS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LicenseSaaS
provider_slug: licensesaas
slug: licensesaas-domain-security
source_filename: licensesaas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: licensesaas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:03:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: licensesaas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/licensesaas/security/licensesaas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Software-as-a-Service
- Licensing
- White Label
---
