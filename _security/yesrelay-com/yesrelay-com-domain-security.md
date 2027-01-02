---
api_specs:
- filename: yesrelay-com-flow-schema-api-openapi.yml
  format: yaml
  label: Relay Flow Schema API
  slug: yesrelay-com-flow-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flow-schema-api-openapi.yml
- filename: yesrelay-com-flows-api-openapi.yml
  format: yaml
  label: Relay Flows API
  slug: yesrelay-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-flows-api-openapi.yml
- filename: yesrelay-com-mcp-api-openapi.yml
  format: yaml
  label: Relay MCP API
  slug: yesrelay-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-mcp-api-openapi.yml
- filename: yesrelay-com-me-api-openapi.yml
  format: yaml
  label: Relay Me API
  slug: yesrelay-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-me-api-openapi.yml
- filename: yesrelay-com-members-api-openapi.yml
  format: yaml
  label: Relay Members API
  slug: yesrelay-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-members-api-openapi.yml
- filename: yesrelay-com-voices-api-openapi.yml
  format: yaml
  label: Relay Voices API
  slug: yesrelay-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-voices-api-openapi.yml
- filename: yesrelay-com-workspaces-api-openapi.yml
  format: yaml
  label: Relay Workspaces API
  slug: yesrelay-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yesrelay-com/openapi/yesrelay-com-workspaces-api-openapi.yml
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
  domain: yesrelay.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 22:56:48 2027 GMT
  host: yesrelay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 18:12:50 2027 GMT
  host: api.yesrelay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Relay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Relay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Relay
provider_slug: yesrelay-com
slug: yesrelay-com-domain-security
source_filename: yesrelay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yesrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 22:56:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.yesrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:12:50 2027 GMT\n  hsts: null\ndomains:\n- domain: yesrelay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yesrelay-com/security/yesrelay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Phone
- Communications
- SMS
- Voice
- Team Collaboration
---
