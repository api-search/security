---
api_specs:
- filename: chatrail-dev-ai-api-openapi.yml
  format: yaml
  label: chatrail-dev AI API
  slug: chatrail-dev-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-ai-api-openapi.yml
- filename: chatrail-dev-auth-api-openapi.yml
  format: yaml
  label: chatrail-dev Auth API
  slug: chatrail-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-auth-api-openapi.yml
- filename: chatrail-dev-billing-api-openapi.yml
  format: yaml
  label: chatrail-dev Billing API
  slug: chatrail-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-billing-api-openapi.yml
- filename: chatrail-dev-connections-api-openapi.yml
  format: yaml
  label: chatrail-dev Connections API
  slug: chatrail-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-connections-api-openapi.yml
- filename: chatrail-dev-groups-api-openapi.yml
  format: yaml
  label: chatrail-dev Groups API
  slug: chatrail-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-groups-api-openapi.yml
- filename: chatrail-dev-internal-api-openapi.yml
  format: yaml
  label: chatrail-dev Internal API
  slug: chatrail-dev-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-internal-api-openapi.yml
- filename: chatrail-dev-mcp-api-openapi.yml
  format: yaml
  label: chatrail-dev MCP API
  slug: chatrail-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-mcp-api-openapi.yml
- filename: chatrail-dev-messages-api-openapi.yml
  format: yaml
  label: chatrail-dev Messages API
  slug: chatrail-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-messages-api-openapi.yml
- filename: chatrail-dev-operational-api-openapi.yml
  format: yaml
  label: chatrail-dev Operational API
  slug: chatrail-dev-operational-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-operational-api-openapi.yml
- filename: chatrail-dev-opt-outs-api-openapi.yml
  format: yaml
  label: chatrail-dev Opt Outs API
  slug: chatrail-dev-opt-outs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-opt-outs-api-openapi.yml
- filename: chatrail-dev-schedules-api-openapi.yml
  format: yaml
  label: chatrail-dev Schedules API
  slug: chatrail-dev-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-schedules-api-openapi.yml
- filename: chatrail-dev-team-api-openapi.yml
  format: yaml
  label: chatrail-dev Team API
  slug: chatrail-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-team-api-openapi.yml
- filename: chatrail-dev-webhooks-api-openapi.yml
  format: yaml
  label: chatrail-dev Webhooks API
  slug: chatrail-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-webhooks-api-openapi.yml
- filename: chatrail-dev-workspace-api-openapi.yml
  format: yaml
  label: chatrail-dev Workspace API
  slug: chatrail-dev-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatrail-dev/openapi/chatrail-dev-workspace-api-openapi.yml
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
  domain: chatrail.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 17 03:01:46 2027 GMT
  host: chatrail.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 09:08:57 2027 GMT
  host: www.chatrail.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: chatrail-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for chatrail-dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: chatrail-dev
provider_slug: chatrail-dev
slug: chatrail-dev-domain-security
source_filename: chatrail-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chatrail.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:01:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.chatrail.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 09:08:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chatrail.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatrail-dev/security/chatrail-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- WhatsApp
- Messaging
- Artificial Intelligence
- Developers
---
