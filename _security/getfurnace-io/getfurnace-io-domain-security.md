---
api_specs:
- filename: getfurnace-io-api-keys-api-openapi.yml
  format: yaml
  label: Furnace API keys API
  slug: getfurnace-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-api-keys-api-openapi.yml
- filename: getfurnace-io-block-list-api-openapi.yml
  format: yaml
  label: Furnace Block list API
  slug: getfurnace-io-block-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-block-list-api-openapi.yml
- filename: getfurnace-io-campaigns-api-openapi.yml
  format: yaml
  label: Furnace Campaigns API
  slug: getfurnace-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-campaigns-api-openapi.yml
- filename: getfurnace-io-feedback-api-openapi.yml
  format: yaml
  label: Furnace Feedback API
  slug: getfurnace-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-feedback-api-openapi.yml
- filename: getfurnace-io-flow-api-openapi.yml
  format: yaml
  label: Furnace Flow API
  slug: getfurnace-io-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-flow-api-openapi.yml
- filename: getfurnace-io-inbox-api-openapi.yml
  format: yaml
  label: Furnace Inbox API
  slug: getfurnace-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-inbox-api-openapi.yml
- filename: getfurnace-io-jobs-api-openapi.yml
  format: yaml
  label: Furnace Jobs API
  slug: getfurnace-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-jobs-api-openapi.yml
- filename: getfurnace-io-lead-fields-api-openapi.yml
  format: yaml
  label: Furnace Lead fields API
  slug: getfurnace-io-lead-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-lead-fields-api-openapi.yml
- filename: getfurnace-io-lead-lists-api-openapi.yml
  format: yaml
  label: Furnace Lead Lists API
  slug: getfurnace-io-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-lead-lists-api-openapi.yml
- filename: getfurnace-io-leads-api-openapi.yml
  format: yaml
  label: Furnace Leads API
  slug: getfurnace-io-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-leads-api-openapi.yml
- filename: getfurnace-io-mailboxes-api-openapi.yml
  format: yaml
  label: Furnace Mailboxes API
  slug: getfurnace-io-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-mailboxes-api-openapi.yml
- filename: getfurnace-io-meta-api-openapi.yml
  format: yaml
  label: Furnace Meta API
  slug: getfurnace-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-meta-api-openapi.yml
- filename: getfurnace-io-people-api-openapi.yml
  format: yaml
  label: Furnace People API
  slug: getfurnace-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-people-api-openapi.yml
- filename: getfurnace-io-stats-api-openapi.yml
  format: yaml
  label: Furnace Stats API
  slug: getfurnace-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-stats-api-openapi.yml
- filename: getfurnace-io-webhooks-api-openapi.yml
  format: yaml
  label: Furnace Webhooks API
  slug: getfurnace-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getfurnace-io/openapi/getfurnace-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getfurnace.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: getfurnace.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Furnace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Furnace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Furnace
provider_slug: getfurnace-io
slug: getfurnace-io-domain-security
source_filename: getfurnace-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getfurnace.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: getfurnace.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getfurnace-io/security/getfurnace-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cold Email
- Email Deliverability
- Sales Engagement
- Outbound Sales
- Lead Generation
- MCP
- Webhook
---
