---
api_specs:
- filename: ciphyr-ai-catalog-api-openapi.yml
  format: yaml
  label: Ciphyr Catalog API
  slug: ciphyr-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-catalog-api-openapi.yml
- filename: ciphyr-ai-discovery-api-openapi.yml
  format: yaml
  label: Ciphyr Discovery API
  slug: ciphyr-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-discovery-api-openapi.yml
- filename: ciphyr-ai-email-check-api-openapi.yml
  format: yaml
  label: Ciphyr Email check API
  slug: ciphyr-ai-email-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-email-check-api-openapi.yml
- filename: ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
  format: yaml
  label: Ciphyr MCP sign-in (OAuth) API
  slug: ciphyr-ai-mcp-sign-in-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-mcp-sign-in-oauth-api-openapi.yml
- filename: ciphyr-ai-orders-api-openapi.yml
  format: yaml
  label: Ciphyr Orders API
  slug: ciphyr-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-orders-api-openapi.yml
- filename: ciphyr-ai-passport-api-openapi.yml
  format: yaml
  label: Ciphyr Passport API
  slug: ciphyr-ai-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-passport-api-openapi.yml
- filename: ciphyr-ai-project-blueprint-api-openapi.yml
  format: yaml
  label: Ciphyr Project Blueprint API
  slug: ciphyr-ai-project-blueprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-project-blueprint-api-openapi.yml
- filename: ciphyr-ai-public-utility-pages-api-openapi.yml
  format: yaml
  label: Ciphyr Public utility pages API
  slug: ciphyr-ai-public-utility-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-public-utility-pages-api-openapi.yml
- filename: ciphyr-ai-refunds-and-wishes-api-openapi.yml
  format: yaml
  label: Ciphyr Refunds and wishes API
  slug: ciphyr-ai-refunds-and-wishes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-refunds-and-wishes-api-openapi.yml
- filename: ciphyr-ai-reviews-and-trust-api-openapi.yml
  format: yaml
  label: Ciphyr Reviews and trust API
  slug: ciphyr-ai-reviews-and-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-reviews-and-trust-api-openapi.yml
- filename: ciphyr-ai-sender-check-api-openapi.yml
  format: yaml
  label: Ciphyr Sender check API
  slug: ciphyr-ai-sender-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-sender-check-api-openapi.yml
- filename: ciphyr-ai-site-check-api-openapi.yml
  format: yaml
  label: Ciphyr Site check API
  slug: ciphyr-ai-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-site-check-api-openapi.yml
- filename: ciphyr-ai-tell-us-api-openapi.yml
  format: yaml
  label: Ciphyr Tell us API
  slug: ciphyr-ai-tell-us-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-tell-us-api-openapi.yml
- filename: ciphyr-ai-top-ups-api-openapi.yml
  format: yaml
  label: Ciphyr Top Ups API
  slug: ciphyr-ai-top-ups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-top-ups-api-openapi.yml
- filename: ciphyr-ai-utilities-api-openapi.yml
  format: yaml
  label: Ciphyr Utilities API
  slug: ciphyr-ai-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ciphyr-ai/openapi/ciphyr-ai-utilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ciphyr.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 20:58:30 2027 GMT
  host: ciphyr.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ciphyr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ciphyr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Ciphyr
provider_slug: ciphyr-ai
slug: ciphyr-ai-domain-security
source_filename: ciphyr-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ciphyr.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 20:58:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ciphyr.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ciphyr-ai/security/ciphyr-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Marketplace
- Webhook
- Automation
- Developer Tools
---
