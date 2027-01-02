---
api_specs:
- filename: reachium-io-actions-api-openapi.yml
  format: yaml
  label: Reachium Actions API
  slug: reachium-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-actions-api-openapi.yml
- filename: reachium-io-campaigns-api-openapi.yml
  format: yaml
  label: Reachium Campaigns API
  slug: reachium-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-campaigns-api-openapi.yml
- filename: reachium-io-conversations-api-openapi.yml
  format: yaml
  label: Reachium Conversations API
  slug: reachium-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-conversations-api-openapi.yml
- filename: reachium-io-leads-api-openapi.yml
  format: yaml
  label: Reachium Leads API
  slug: reachium-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-leads-api-openapi.yml
- filename: reachium-io-messages-api-openapi.yml
  format: yaml
  label: Reachium Messages API
  slug: reachium-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-messages-api-openapi.yml
- filename: reachium-io-meta-api-openapi.yml
  format: yaml
  label: Reachium Meta API
  slug: reachium-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-meta-api-openapi.yml
- filename: reachium-io-replies-api-openapi.yml
  format: yaml
  label: Reachium Replies API
  slug: reachium-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-replies-api-openapi.yml
- filename: reachium-io-webhooks-api-openapi.yml
  format: yaml
  label: Reachium Webhooks API
  slug: reachium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachium-io/openapi/reachium-io-webhooks-api-openapi.yml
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
  domain: reachium.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 19:33:35 2027 GMT
  host: reachium.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 03:40:22 2027 GMT
  host: www.reachium.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 16:04:50 2027 GMT
  host: app.reachium.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reachium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reachium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reachium
provider_slug: reachium-io
slug: reachium-io-domain-security
source_filename: reachium-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reachium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:33:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.reachium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:40:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.reachium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:04:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: reachium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reachium-io/security/reachium-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Software-as-a-Service
- LinkedIn
- Automation
- Outreach
---
