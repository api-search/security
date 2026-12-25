---
api_specs:
- filename: letterdrop-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Accounts API
  slug: letterdrop-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-accounts-api-openapi.yml
- filename: letterdrop-analytics-api-openapi.yml
  format: yaml
  label: Letterdrop Analytics API
  slug: letterdrop-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-analytics-api-openapi.yml
- filename: letterdrop-buyer-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Buyer filters API
  slug: letterdrop-buyer-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-buyer-filters-api-openapi.yml
- filename: letterdrop-company-context-api-openapi.yml
  format: yaml
  label: Letterdrop Company context API
  slug: letterdrop-company-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-company-context-api-openapi.yml
- filename: letterdrop-contacts-api-openapi.yml
  format: yaml
  label: Letterdrop Contacts API
  slug: letterdrop-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-contacts-api-openapi.yml
- filename: letterdrop-filters-api-openapi.yml
  format: yaml
  label: Letterdrop Filters API
  slug: letterdrop-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-filters-api-openapi.yml
- filename: letterdrop-public-profiles-api-openapi.yml
  format: yaml
  label: Letterdrop Public profiles API
  slug: letterdrop-public-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-public-profiles-api-openapi.yml
- filename: letterdrop-target-accounts-api-openapi.yml
  format: yaml
  label: Letterdrop Target accounts API
  slug: letterdrop-target-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-target-accounts-api-openapi.yml
- filename: letterdrop-vendors-api-openapi.yml
  format: yaml
  label: Letterdrop Vendors API
  slug: letterdrop-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-vendors-api-openapi.yml
- filename: letterdrop-workflows-api-openapi.yml
  format: yaml
  label: Letterdrop Workflows API
  slug: letterdrop-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workflows-api-openapi.yml
- filename: letterdrop-workspaces-api-openapi.yml
  format: yaml
  label: Letterdrop Workspaces API
  slug: letterdrop-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letterdrop/openapi/letterdrop-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: letterdrop.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
  - zoom
hosts:
- cert_expires: Feb 16 18:24:49 2027 GMT
  host: letterdrop.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Letterdrop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Letterdrop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Letterdrop
provider_slug: letterdrop
slug: letterdrop-domain-security
source_filename: letterdrop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: letterdrop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:24:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: letterdrop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/letterdrop/security/letterdrop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales Intelligence
- Competitive Intelligence
- Buyer Intent
- B2B Sales
- Account Based Marketing
- Webhooks
- REST API
---
