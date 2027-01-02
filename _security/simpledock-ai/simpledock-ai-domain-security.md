---
api_specs:
- filename: simpledock-ai-agent-signup-api-openapi.yml
  format: yaml
  label: SimpleDock Agent signup API
  slug: simpledock-ai-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-agent-signup-api-openapi.yml
- filename: simpledock-ai-analytics-api-openapi.yml
  format: yaml
  label: SimpleDock Analytics API
  slug: simpledock-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-analytics-api-openapi.yml
- filename: simpledock-ai-appointments-api-openapi.yml
  format: yaml
  label: SimpleDock Appointments API
  slug: simpledock-ai-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-appointments-api-openapi.yml
- filename: simpledock-ai-availability-api-openapi.yml
  format: yaml
  label: SimpleDock Availability API
  slug: simpledock-ai-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-availability-api-openapi.yml
- filename: simpledock-ai-locations-api-openapi.yml
  format: yaml
  label: SimpleDock Locations API
  slug: simpledock-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-locations-api-openapi.yml
- filename: simpledock-ai-platform-api-openapi.yml
  format: yaml
  label: SimpleDock Platform API
  slug: simpledock-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-platform-api-openapi.yml
- filename: simpledock-ai-public-api-openapi.yml
  format: yaml
  label: SimpleDock Public API
  slug: simpledock-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-public-api-openapi.yml
- filename: simpledock-ai-webhooks-api-openapi.yml
  format: yaml
  label: SimpleDock Webhooks API
  slug: simpledock-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simpledock-ai/openapi/simpledock-ai-webhooks-api-openapi.yml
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
  domain: simpledock.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 06:20:52 2027 GMT
  host: simpledock.ai
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SimpleDock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpleDock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SimpleDock
provider_slug: simpledock-ai
slug: simpledock-ai-domain-security
source_filename: simpledock-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simpledock.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:20:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: simpledock.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simpledock-ai/security/simpledock-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dock Scheduling
- Logistics
- Warehouse
- AI Assistant
---
