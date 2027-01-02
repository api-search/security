---
api_specs:
- filename: heylinked-io-campaigns-api-openapi.yml
  format: yaml
  label: HeyLinked Campaigns API
  slug: heylinked-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-campaigns-api-openapi.yml
- filename: heylinked-io-companies-api-openapi.yml
  format: yaml
  label: HeyLinked Companies API
  slug: heylinked-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-companies-api-openapi.yml
- filename: heylinked-io-crm-api-openapi.yml
  format: yaml
  label: HeyLinked CRM API
  slug: heylinked-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-crm-api-openapi.yml
- filename: heylinked-io-inquiries-api-openapi.yml
  format: yaml
  label: HeyLinked Inquiries API
  slug: heylinked-io-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-inquiries-api-openapi.yml
- filename: heylinked-io-lists-api-openapi.yml
  format: yaml
  label: HeyLinked Lists API
  slug: heylinked-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-lists-api-openapi.yml
- filename: heylinked-io-me-api-openapi.yml
  format: yaml
  label: HeyLinked Me API
  slug: heylinked-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-me-api-openapi.yml
- filename: heylinked-io-options-api-openapi.yml
  format: yaml
  label: HeyLinked Options API
  slug: heylinked-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-options-api-openapi.yml
- filename: heylinked-io-people-api-openapi.yml
  format: yaml
  label: HeyLinked People API
  slug: heylinked-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-people-api-openapi.yml
- filename: heylinked-io-replies-api-openapi.yml
  format: yaml
  label: HeyLinked Replies API
  slug: heylinked-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-replies-api-openapi.yml
- filename: heylinked-io-saved-searches-api-openapi.yml
  format: yaml
  label: HeyLinked Saved Searches API
  slug: heylinked-io-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-saved-searches-api-openapi.yml
- filename: heylinked-io-signals-api-openapi.yml
  format: yaml
  label: HeyLinked Signals API
  slug: heylinked-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-signals-api-openapi.yml
- filename: heylinked-io-unlocks-api-openapi.yml
  format: yaml
  label: HeyLinked Unlocks API
  slug: heylinked-io-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-unlocks-api-openapi.yml
- filename: heylinked-io-webhooks-api-openapi.yml
  format: yaml
  label: HeyLinked Webhooks API
  slug: heylinked-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: heylinked.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 09:46:39 2027 GMT
  host: heylinked.io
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
name: HeyLinked Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeyLinked, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HeyLinked
provider_slug: heylinked-io
slug: heylinked-io-domain-security
source_filename: heylinked-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heylinked.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:46:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heylinked.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heylinked-io/security/heylinked-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Lead Generation
- Sales
- Outbound
- Email Marketing
- B2B Data
- MCP
- Switzerland
---
