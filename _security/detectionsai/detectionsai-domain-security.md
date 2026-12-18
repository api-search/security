---
api_specs:
- filename: detectionsai-authentication-api-openapi.yml
  format: yaml
  label: Detections.ai Authentication API
  slug: detectionsai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-authentication-api-openapi.yml
- filename: detectionsai-community-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Community webhooks API
  slug: detectionsai-community-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-community-webhooks-api-openapi.yml
- filename: detectionsai-nightwatch-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch webhooks API
  slug: detectionsai-nightwatch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-webhooks-api-openapi.yml
- filename: detectionsai-projects-api-openapi.yml
  format: yaml
  label: Detections.ai Projects API
  slug: detectionsai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-projects-api-openapi.yml
- filename: detectionsai-saved-filter-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Saved filter webhooks API
  slug: detectionsai-saved-filter-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-saved-filter-webhooks-api-openapi.yml
- filename: detectionsai-tasks-api-openapi.yml
  format: yaml
  label: Detections.ai Tasks API
  slug: detectionsai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-tasks-api-openapi.yml
- filename: detectionsai-nightwatch-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch API
  slug: detectionsai-nightwatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-api-openapi.yml
- filename: detectionsai-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Webhooks API
  slug: detectionsai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: detections.ai
  spf: true
hosts:
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: detections.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Detections.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Detections.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Detections.ai
provider_slug: detectionsai
slug: detectionsai-domain-security
source_filename: detectionsai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: detections.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: detections.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/detectionsai/security/detectionsai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cybersecurity
- Detection Engineering
- Threat Hunting
- Threat Intelligence
- SIEM
- Security Operations
- MCP
---
