---
api_specs:
- filename: whatsync-app-account-api-openapi.yml
  format: yaml
  label: whatsync-app Account API
  slug: whatsync-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-account-api-openapi.yml
- filename: whatsync-app-business-and-pricing-api-openapi.yml
  format: yaml
  label: whatsync-app Business and pricing API
  slug: whatsync-app-business-and-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-business-and-pricing-api-openapi.yml
- filename: whatsync-app-business-templates-attio-workflows-api-openapi.yml
  format: yaml
  label: whatsync-app Business templates (Attio workflows) API
  slug: whatsync-app-business-templates-attio-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-business-templates-attio-workflows-api-openapi.yml
- filename: whatsync-app-campaigns-api-openapi.yml
  format: yaml
  label: whatsync-app Campaigns API
  slug: whatsync-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-campaigns-api-openapi.yml
- filename: whatsync-app-forms-api-openapi.yml
  format: yaml
  label: whatsync-app Forms API
  slug: whatsync-app-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-forms-api-openapi.yml
- filename: whatsync-app-groups-api-openapi.yml
  format: yaml
  label: whatsync-app Groups API
  slug: whatsync-app-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-groups-api-openapi.yml
- filename: whatsync-app-reading-and-account-api-openapi.yml
  format: yaml
  label: whatsync-app Reading and account API
  slug: whatsync-app-reading-and-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-reading-and-account-api-openapi.yml
- filename: whatsync-app-saving-and-filters-api-openapi.yml
  format: yaml
  label: whatsync-app Saving and filters API
  slug: whatsync-app-saving-and-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-saving-and-filters-api-openapi.yml
- filename: whatsync-app-sending-and-message-actions-api-openapi.yml
  format: yaml
  label: whatsync-app Sending and message actions API
  slug: whatsync-app-sending-and-message-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-sending-and-message-actions-api-openapi.yml
- filename: whatsync-app-webhooks-api-openapi.yml
  format: yaml
  label: whatsync-app Webhooks API
  slug: whatsync-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatsync-app/openapi/whatsync-app-webhooks-api-openapi.yml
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
  domain: whatsync.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 11:00:44 2027 GMT
  host: whatsync.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: whatsync-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for whatsync-app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: whatsync-app
provider_slug: whatsync-app
slug: whatsync-app-domain-security
source_filename: whatsync-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatsync.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:00:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whatsync.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatsync-app/security/whatsync-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WhatsApp
- Artificial Intelligence
- ChatGPT
- Claude
- Integration
- MCP
---
