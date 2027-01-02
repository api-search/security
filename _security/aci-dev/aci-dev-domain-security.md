---
api_specs:
- filename: aci-dev-app-configurations-api-openapi.yml
  format: yaml
  label: ACI.dev App Configurations API
  slug: aci-dev-app-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aci-dev/openapi/aci-dev-app-configurations-api-openapi.yml
- filename: aci-dev-apps-api-openapi.yml
  format: yaml
  label: ACI.dev Apps API
  slug: aci-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aci-dev/openapi/aci-dev-apps-api-openapi.yml
- filename: aci-dev-functions-api-openapi.yml
  format: yaml
  label: ACI.dev Functions API
  slug: aci-dev-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aci-dev/openapi/aci-dev-functions-api-openapi.yml
- filename: aci-dev-linked-accounts-api-openapi.yml
  format: yaml
  label: ACI.dev Linked Accounts API
  slug: aci-dev-linked-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aci-dev/openapi/aci-dev-linked-accounts-api-openapi.yml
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
  domain: aci.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 23:25:09 2027 GMT
  host: www.aci.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 20:17:32 2027 GMT
  host: aci.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.aci.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ACI.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACI.dev, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ACI.dev
provider_slug: aci-dev
slug: aci-dev-domain-security
source_filename: aci-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aci.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:25:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: aci.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:17:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.aci.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aci.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aci-dev/security/aci-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Agent Infrastructure
- Agents
- Artificial Intelligence
- Function Calling
- MCP
- OAuth
- Open Source
- Tool Calling
- Vibe Ops
- Authentication
---
