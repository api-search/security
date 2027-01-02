---
api_specs:
- filename: aruon-ai-coverage-api-openapi.yml
  format: yaml
  label: Aruon AI Coverage API
  slug: aruon-ai-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-coverage-api-openapi.yml
- filename: aruon-ai-hub-api-openapi.yml
  format: yaml
  label: Aruon AI Hub API
  slug: aruon-ai-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-hub-api-openapi.yml
- filename: aruon-ai-mcp-api-openapi.yml
  format: yaml
  label: Aruon AI MCP API
  slug: aruon-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-mcp-api-openapi.yml
- filename: aruon-ai-platform-coverage-json-api-openapi.yml
  format: yaml
  label: Aruon AI Platform Coverage.json API
  slug: aruon-ai-platform-coverage-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-platform-coverage-json-api-openapi.yml
- filename: aruon-ai-well-known-api-openapi.yml
  format: yaml
  label: Aruon AI .well Known API
  slug: aruon-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-well-known-api-openapi.yml
- filename: aruon-ai-pricing-json-api-openapi.yml
  format: yaml
  label: Aruon AI Pricing.json API
  slug: aruon-ai-pricing-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aruon-ai/openapi/aruon-ai-pricing-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aruon.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Mar 18 22:44:28 2027 GMT
  host: aruon.ai
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aruon AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aruon AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aruon AI
provider_slug: aruon-ai
slug: aruon-ai-domain-security
source_filename: aruon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aruon.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 22:44:28 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: aruon.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aruon-ai/security/aruon-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- MCP
- AI Agents
- Small Business
- AI Receptionist
- Security
- Real Estate Research
- Agentic Commerce
---
