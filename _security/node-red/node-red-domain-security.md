---
api_specs:
- filename: node-red-auth-api-openapi.yml
  format: yaml
  label: Node-RED Auth API
  slug: node-red-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-auth-api-openapi.yml
- filename: node-red-diagnostics-api-openapi.yml
  format: yaml
  label: Node-RED Diagnostics API
  slug: node-red-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-diagnostics-api-openapi.yml
- filename: node-red-flow-api-openapi.yml
  format: yaml
  label: Node-RED Flow API
  slug: node-red-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-flow-api-openapi.yml
- filename: node-red-flows-api-openapi.yml
  format: yaml
  label: Node-RED Flows API
  slug: node-red-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-flows-api-openapi.yml
- filename: node-red-nodes-api-openapi.yml
  format: yaml
  label: Node-RED Nodes API
  slug: node-red-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-nodes-api-openapi.yml
- filename: node-red-settings-api-openapi.yml
  format: yaml
  label: Node-RED Settings API
  slug: node-red-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/node-red/openapi/node-red-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nodered.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 08:02:19 2027 GMT
  host: nodered.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Node-RED Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Node-RED, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Node-RED
provider_slug: node-red
slug: node-red-domain-security
source_filename: node-red-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nodered.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 08:02:19 2027 GMT\n  hsts: false\ndomains:\n- domain: nodered.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/node-red/security/node-red-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Self-Hosted
- Workflow Automation
- Flow-Based Programming
- IoT
---
