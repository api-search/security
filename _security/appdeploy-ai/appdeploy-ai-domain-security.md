---
api_specs:
- filename: appdeploy-ai-mcp-api-openapi.yml
  format: yaml
  label: appdeploy-ai MCP API
  slug: appdeploy-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdeploy-ai/openapi/appdeploy-ai-mcp-api-openapi.yml
- filename: appdeploy-ai-oauth-discovery-api-openapi.yml
  format: yaml
  label: appdeploy-ai OAuth discovery API
  slug: appdeploy-ai-oauth-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appdeploy-ai/openapi/appdeploy-ai-oauth-discovery-api-openapi.yml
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
  domain: appdeploy.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: appdeploy.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: api-v2.appdeploy.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: appdeploy-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for appdeploy-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: appdeploy-ai
provider_slug: appdeploy-ai
slug: appdeploy-ai-domain-security
source_filename: appdeploy-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appdeploy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-v2.appdeploy.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: appdeploy.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appdeploy-ai/security/appdeploy-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Deployment
- Platform
- Low-Code
- Automation
---
