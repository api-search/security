---
api_specs:
- filename: bramante-acp-api-openapi.yml
  format: yaml
  label: Bramante Biologics Acp API
  slug: bramante-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-acp-api-openapi.yml
- filename: bramante-agent-feedback-api-openapi.yml
  format: yaml
  label: Bramante Biologics Agent Feedback API
  slug: bramante-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-agent-feedback-api-openapi.yml
- filename: bramante-catalog-api-openapi.yml
  format: yaml
  label: Bramante Biologics Catalog API
  slug: bramante-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-catalog-api-openapi.yml
- filename: bramante-mcp-api-openapi.yml
  format: yaml
  label: Bramante Biologics MCP API
  slug: bramante-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-mcp-api-openapi.yml
- filename: bramante-product-requests-api-openapi.yml
  format: yaml
  label: Bramante Biologics Product Requests API
  slug: bramante-product-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-product-requests-api-openapi.yml
- filename: bramante-support-api-openapi.yml
  format: yaml
  label: Bramante Biologics Support API
  slug: bramante-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bramante/openapi/bramante-support-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: bramantebio.com
  spf: true
hosts:
- cert_expires: Jun  7 23:59:59 2027 GMT
  host: www.bramantebio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bramante Biologics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bramante Biologics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bramante Biologics
provider_slug: bramante
slug: bramante-domain-security
source_filename: bramante-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bramantebio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: bramantebio.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bramante/security/bramante-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Biotechnology
- Life Sciences
- Lab Reagents
- Cell Culture Media
- E-Commerce
- AI Agents
---
