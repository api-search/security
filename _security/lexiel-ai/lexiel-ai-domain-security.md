---
api_specs:
- filename: lexiel-ai-agenda-api-openapi.yml
  format: yaml
  label: Lexiel Agenda API
  slug: lexiel-ai-agenda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-agenda-api-openapi.yml
- filename: lexiel-ai-anal-tica-api-openapi.yml
  format: yaml
  label: Lexiel Analítica API
  slug: lexiel-ai-anal-tica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-anal-tica-api-openapi.yml
- filename: lexiel-ai-chat-ia-api-openapi.yml
  format: yaml
  label: Lexiel Chat IA API
  slug: lexiel-ai-chat-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-chat-ia-api-openapi.yml
- filename: lexiel-ai-clientes-api-openapi.yml
  format: yaml
  label: Lexiel Clientes API
  slug: lexiel-ai-clientes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-clientes-api-openapi.yml
- filename: lexiel-ai-documentos-api-openapi.yml
  format: yaml
  label: Lexiel Documentos API
  slug: lexiel-ai-documentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-documentos-api-openapi.yml
- filename: lexiel-ai-expedientes-api-openapi.yml
  format: yaml
  label: Lexiel Expedientes API
  slug: lexiel-ai-expedientes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-expedientes-api-openapi.yml
- filename: lexiel-ai-facturaci-n-api-openapi.yml
  format: yaml
  label: Lexiel Facturación API
  slug: lexiel-ai-facturaci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexiel-ai/openapi/lexiel-ai-facturaci-n-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lexiel.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 24 22:20:34 2027 GMT
  host: lexiel.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 22:20:17 2027 GMT
  host: api.lexiel.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lexiel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lexiel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lexiel
provider_slug: lexiel-ai
slug: lexiel-ai-domain-security
source_filename: lexiel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lexiel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 22:20:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lexiel.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:20:17 2027 GMT\n  hsts: null\ndomains:\n- domain: lexiel.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexiel-ai/security/lexiel-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal Tech
- Artificial Intelligence
- Automation
- Spain
- Latin America
---
