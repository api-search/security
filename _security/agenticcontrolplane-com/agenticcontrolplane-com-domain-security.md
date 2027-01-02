---
api_specs:
- filename: agenticcontrolplane-com-agents-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Agents API
  slug: agenticcontrolplane-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-agents-api-openapi.yml
- filename: agenticcontrolplane-com-credentials-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Credentials API
  slug: agenticcontrolplane-com-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-credentials-api-openapi.yml
- filename: agenticcontrolplane-com-delegation-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Delegation API
  slug: agenticcontrolplane-com-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-delegation-api-openapi.yml
- filename: agenticcontrolplane-com-introspect-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Introspect API
  slug: agenticcontrolplane-com-introspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-introspect-api-openapi.yml
- filename: agenticcontrolplane-com-mcp-api-openapi.yml
  format: yaml
  label: Agentic Control Plane MCP API
  slug: agenticcontrolplane-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-mcp-api-openapi.yml
- filename: agenticcontrolplane-com-meta-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Meta API
  slug: agenticcontrolplane-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-meta-api-openapi.yml
- filename: agenticcontrolplane-com-proxy-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Proxy API
  slug: agenticcontrolplane-com-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-proxy-api-openapi.yml
- filename: agenticcontrolplane-com-runs-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Runs API
  slug: agenticcontrolplane-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-runs-api-openapi.yml
- filename: agenticcontrolplane-com-sandbox-api-openapi.yml
  format: yaml
  label: Agentic Control Plane Sandbox API
  slug: agenticcontrolplane-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agenticcontrolplane-com/openapi/agenticcontrolplane-com-sandbox-api-openapi.yml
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
  domain: agenticcontrolplane.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 08:55:48 2027 GMT
  host: agenticcontrolplane.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 03:44:40 2027 GMT
  host: api.agenticcontrolplane.com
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
name: Agentic Control Plane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentic Control Plane, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agentic Control Plane
provider_slug: agenticcontrolplane-com
slug: agenticcontrolplane-com-domain-security
source_filename: agenticcontrolplane-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenticcontrolplane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.agenticcontrolplane.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 03:44:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agenticcontrolplane.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agenticcontrolplane-com/security/agenticcontrolplane-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Control Plane
- Tool Management
- Monitoring
---
