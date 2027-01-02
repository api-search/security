---
api_specs:
- filename: snapback-sh-agents-api-openapi.yml
  format: yaml
  label: Snapback Agents API
  slug: snapback-sh-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-agents-api-openapi.yml
- filename: snapback-sh-channels-api-openapi.yml
  format: yaml
  label: Snapback Channels API
  slug: snapback-sh-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-channels-api-openapi.yml
- filename: snapback-sh-failure-classes-api-openapi.yml
  format: yaml
  label: Snapback Failure Classes API
  slug: snapback-sh-failure-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-failure-classes-api-openapi.yml
- filename: snapback-sh-health-api-openapi.yml
  format: yaml
  label: Snapback Health API
  slug: snapback-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-health-api-openapi.yml
- filename: snapback-sh-internal-api-openapi.yml
  format: yaml
  label: Snapback Internal API
  slug: snapback-sh-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-internal-api-openapi.yml
- filename: snapback-sh-mcp-api-openapi.yml
  format: yaml
  label: Snapback MCP API
  slug: snapback-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-mcp-api-openapi.yml
- filename: snapback-sh-sources-api-openapi.yml
  format: yaml
  label: Snapback Sources API
  slug: snapback-sh-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-sources-api-openapi.yml
- filename: snapback-sh-status-api-openapi.yml
  format: yaml
  label: Snapback Status API
  slug: snapback-sh-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-status-api-openapi.yml
- filename: snapback-sh-verdicts-api-openapi.yml
  format: yaml
  label: Snapback Verdicts API
  slug: snapback-sh-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-verdicts-api-openapi.yml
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
  domain: snapback.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 12:02:16 2027 GMT
  host: snapback.sh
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
- cert_expires: Mar 16 20:53:50 2027 GMT
  host: api.snapback.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Snapback Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snapback, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Snapback
provider_slug: snapback-sh
slug: snapback-sh-domain-security
source_filename: snapback-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapback.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:02:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.snapback.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:53:50 2027 GMT\n  hsts: null\ndomains:\n- domain: snapback.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapback-sh/security/snapback-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- AgentOps
- Debugging
- Monitoring
- MCP
---
