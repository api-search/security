---
api_specs:
- filename: robutler-ai-access-tokens-api-openapi.yml
  format: yaml
  label: Robutler Access Tokens API
  slug: robutler-ai-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-access-tokens-api-openapi.yml
- filename: robutler-ai-agents-api-openapi.yml
  format: yaml
  label: Robutler Agents API
  slug: robutler-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-agents-api-openapi.yml
- filename: robutler-ai-auth-api-openapi.yml
  format: yaml
  label: Robutler Auth API
  slug: robutler-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-auth-api-openapi.yml
- filename: robutler-ai-chat-api-openapi.yml
  format: yaml
  label: Robutler Chat API
  slug: robutler-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-chat-api-openapi.yml
- filename: robutler-ai-discovery-api-openapi.yml
  format: yaml
  label: Robutler Discovery API
  slug: robutler-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-discovery-api-openapi.yml
- filename: robutler-ai-domains-api-openapi.yml
  format: yaml
  label: Robutler Domains API
  slug: robutler-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-domains-api-openapi.yml
- filename: robutler-ai-integrations-api-openapi.yml
  format: yaml
  label: Robutler Integrations API
  slug: robutler-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-integrations-api-openapi.yml
- filename: robutler-ai-payments-api-openapi.yml
  format: yaml
  label: Robutler Payments API
  slug: robutler-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robutler-ai/openapi/robutler-ai-payments-api-openapi.yml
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
  domain: robutler.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 18 18:25:54 2027 GMT
  host: robutler.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Robutler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Robutler, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Robutler
provider_slug: robutler-ai
slug: robutler-ai-domain-security
source_filename: robutler-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robutler.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 18:25:54 2027 GMT\n  hsts: false\ndomains:\n- domain: robutler.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robutler-ai/security/robutler-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Platform
- Marketplace
- Remix
- Beta
---
