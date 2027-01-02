---
api_specs:
- filename: gixo-ai-account-api-openapi.yml
  format: yaml
  label: Gixo Account API
  slug: gixo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-account-api-openapi.yml
- filename: gixo-ai-arc-api-openapi.yml
  format: yaml
  label: Gixo Arc API
  slug: gixo-ai-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-arc-api-openapi.yml
- filename: gixo-ai-business-api-openapi.yml
  format: yaml
  label: Gixo Business API
  slug: gixo-ai-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-business-api-openapi.yml
- filename: gixo-ai-folio-api-openapi.yml
  format: yaml
  label: Gixo Folio API
  slug: gixo-ai-folio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-folio-api-openapi.yml
- filename: gixo-ai-keystoneapi-api-openapi.yml
  format: yaml
  label: Gixo Keystone API
  slug: gixo-ai-keystoneapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-keystoneapi-api-openapi.yml
- filename: gixo-ai-lex-api-openapi.yml
  format: yaml
  label: Gixo Lex API
  slug: gixo-ai-lex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lex-api-openapi.yml
- filename: gixo-ai-lumen-api-openapi.yml
  format: yaml
  label: Gixo Lumen API
  slug: gixo-ai-lumen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lumen-api-openapi.yml
- filename: gixo-ai-platformcatalog-api-openapi.yml
  format: yaml
  label: Gixo Platform Catalog API
  slug: gixo-ai-platformcatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcatalog-api-openapi.yml
- filename: gixo-ai-platformcommerce-api-openapi.yml
  format: yaml
  label: Gixo Platform Commerce API
  slug: gixo-ai-platformcommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcommerce-api-openapi.yml
- filename: gixo-ai-platformcredentials-api-openapi.yml
  format: yaml
  label: Gixo Platform Credentials API
  slug: gixo-ai-platformcredentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcredentials-api-openapi.yml
- filename: gixo-ai-platformevaluation-api-openapi.yml
  format: yaml
  label: Gixo Platform Evaluation API
  slug: gixo-ai-platformevaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformevaluation-api-openapi.yml
- filename: gixo-ai-platformnative-api-openapi.yml
  format: yaml
  label: Gixo Platform Native API
  slug: gixo-ai-platformnative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformnative-api-openapi.yml
- filename: gixo-ai-platformsandbox-api-openapi.yml
  format: yaml
  label: Gixo Platform Sandbox API
  slug: gixo-ai-platformsandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformsandbox-api-openapi.yml
- filename: gixo-ai-prism-api-openapi.yml
  format: yaml
  label: Gixo Prism API
  slug: gixo-ai-prism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-prism-api-openapi.yml
- filename: gixo-ai-quill-api-openapi.yml
  format: yaml
  label: Gixo Quill API
  slug: gixo-ai-quill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-quill-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gixo.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: gixo.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gixo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gixo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gixo
provider_slug: gixo-ai
slug: gixo-ai-domain-security
source_filename: gixo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gixo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gixo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gixo-ai/security/gixo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Presentations
- Proposals
- Content Generation
- Legal
- Charts
- MCP
- Project Management
- Documents
---
