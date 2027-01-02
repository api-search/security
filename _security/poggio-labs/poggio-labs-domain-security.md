---
api_specs:
- filename: poggio-labs-api-tokens-api-openapi.yml
  format: yaml
  label: Poggio Labs API Tokens API
  slug: poggio-labs-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poggio-labs/openapi/poggio-labs-api-tokens-api-openapi.yml
- filename: poggio-labs-authentication-api-openapi.yml
  format: yaml
  label: Poggio Labs Authentication API
  slug: poggio-labs-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poggio-labs/openapi/poggio-labs-authentication-api-openapi.yml
- filename: poggio-labs-goals-api-openapi.yml
  format: yaml
  label: Poggio Labs Goals API
  slug: poggio-labs-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poggio-labs/openapi/poggio-labs-goals-api-openapi.yml
- filename: poggio-labs-organizations-api-openapi.yml
  format: yaml
  label: Poggio Labs Organizations API
  slug: poggio-labs-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poggio-labs/openapi/poggio-labs-organizations-api-openapi.yml
- filename: poggio-labs-system-api-openapi.yml
  format: yaml
  label: Poggio Labs System API
  slug: poggio-labs-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poggio-labs/openapi/poggio-labs-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: poggio.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 17:37:46 2027 GMT
  host: poggio.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 23:35:25 2027 GMT
  host: api.poggio.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 23:35:25 2027 GMT
  host: mcp.poggio.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Poggio Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poggio Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Poggio Labs
provider_slug: poggio-labs
slug: poggio-labs-domain-security
source_filename: poggio-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poggio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:37:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.poggio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:35:25 2027 GMT\n  hsts: null\n- host: mcp.poggio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:35:25 2027 GMT\n  hsts: null\ndomains:\n- domain: poggio.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/poggio-labs/security/poggio-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Revenue Intelligence
- Sales
- Account Intelligence
- CRM
- Salesforce
- MCP
- AI Agents
- Enterprise
- Open Source
- Goals
- Gong
- Slack
- Revenue
- Automation
---
