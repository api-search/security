---
api_specs:
- filename: karada-admin-api-openapi.yml
  format: yaml
  label: Karada AI Admin API
  slug: karada-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-admin-api-openapi.yml
- filename: karada-auth-api-openapi.yml
  format: yaml
  label: Karada AI Auth API
  slug: karada-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-auth-api-openapi.yml
- filename: karada-billing-api-openapi.yml
  format: yaml
  label: Karada AI Billing API
  slug: karada-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-billing-api-openapi.yml
- filename: karada-deployments-api-openapi.yml
  format: yaml
  label: Karada AI Deployments API
  slug: karada-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-deployments-api-openapi.yml
- filename: karada-feedback-api-openapi.yml
  format: yaml
  label: Karada AI Feedback API
  slug: karada-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-feedback-api-openapi.yml
- filename: karada-gateway-api-openapi.yml
  format: yaml
  label: Karada AI Gateway API
  slug: karada-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-gateway-api-openapi.yml
- filename: karada-marketplace-api-openapi.yml
  format: yaml
  label: Karada AI Marketplace API
  slug: karada-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-marketplace-api-openapi.yml
- filename: karada-mcp-api-openapi.yml
  format: yaml
  label: Karada AI MCP API
  slug: karada-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-mcp-api-openapi.yml
- filename: karada-newsletter-api-openapi.yml
  format: yaml
  label: Karada AI Newsletter API
  slug: karada-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-newsletter-api-openapi.yml
- filename: karada-pricing-api-openapi.yml
  format: yaml
  label: Karada AI Pricing API
  slug: karada-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-pricing-api-openapi.yml
- filename: karada-projects-api-openapi.yml
  format: yaml
  label: Karada AI Projects API
  slug: karada-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-projects-api-openapi.yml
- filename: karada-registry-api-openapi.yml
  format: yaml
  label: Karada AI Registry API
  slug: karada-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-registry-api-openapi.yml
- filename: karada-system-api-openapi.yml
  format: yaml
  label: Karada AI System API
  slug: karada-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-system-api-openapi.yml
- filename: karada-teams-api-openapi.yml
  format: yaml
  label: Karada AI Teams API
  slug: karada-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-teams-api-openapi.yml
- filename: karada-user-api-openapi.yml
  format: yaml
  label: Karada AI User API
  slug: karada-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karada/openapi/karada-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: karada.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 14:39:43 2027 GMT
  host: karada.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 22:51:46 2027 GMT
  host: docs.karada.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 14:34:00 2027 GMT
  host: api.karada.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Karada AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Karada AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Karada AI
provider_slug: karada
slug: karada-domain-security
source_filename: karada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: karada.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:39:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.karada.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 22:51:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.karada.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:34:00 2027 GMT\n  hsts: null\ndomains:\n- domain: karada.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/karada/security/karada-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Platform
- MCP
- Automation
---
