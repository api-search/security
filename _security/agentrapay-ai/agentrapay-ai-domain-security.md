---
api_specs:
- filename: agentrapay-ai-agents-api-openapi.yml
  format: yaml
  label: Agentra Agents API
  slug: agentrapay-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-agents-api-openapi.yml
- filename: agentrapay-ai-authorizations-api-openapi.yml
  format: yaml
  label: Agentra Authorizations API
  slug: agentrapay-ai-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-authorizations-api-openapi.yml
- filename: agentrapay-ai-health-api-openapi.yml
  format: yaml
  label: Agentra Health API
  slug: agentrapay-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-health-api-openapi.yml
- filename: agentrapay-ai-trust-api-openapi.yml
  format: yaml
  label: Agentra Trust API
  slug: agentrapay-ai-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-trust-api-openapi.yml
- filename: agentrapay-ai-wallets-api-openapi.yml
  format: yaml
  label: Agentra Wallets API
  slug: agentrapay-ai-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentrapay-ai/openapi/agentrapay-ai-wallets-api-openapi.yml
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
  domain: agentrapay.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 09:53:50 2027 GMT
  host: agentrapay.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 06:43:58 2027 GMT
  host: api.agentrapay.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agentra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agentra
provider_slug: agentrapay-ai
slug: agentrapay-ai-domain-security
source_filename: agentrapay-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentrapay.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:53:50 2027 GMT\n  hsts: false\n- host: api.agentrapay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:43:58 2027 GMT\n  hsts: null\ndomains:\n- domain: agentrapay.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentrapay-ai/security/agentrapay-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity Verification
- Reputation Scoring
- Transaction Authorization
- Non-Custodial Wallet
- Agent Infrastructure
---
