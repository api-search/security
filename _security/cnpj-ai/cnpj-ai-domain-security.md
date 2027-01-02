---
api_specs:
- filename: cnpj-ai-cat-logo-api-openapi.yml
  format: yaml
  label: cnpj.ai Catálogo API
  slug: cnpj-ai-cat-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-cat-logo-api-openapi.yml
- filename: cnpj-ai-consulta-de-cnpj-api-openapi.yml
  format: yaml
  label: cnpj.ai Consulta de CNPJ API
  slug: cnpj-ai-consulta-de-cnpj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-consulta-de-cnpj-api-openapi.yml
- filename: cnpj-ai-empresas-api-openapi.yml
  format: yaml
  label: cnpj.ai Empresas API
  slug: cnpj-ai-empresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-empresas-api-openapi.yml
- filename: cnpj-ai-empresas-fontes-api-openapi.yml
  format: yaml
  label: cnpj.ai empresas — fontes API
  slug: cnpj-ai-empresas-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-empresas-fontes-api-openapi.yml
- filename: cnpj-ai-estabelecimentos-api-openapi.yml
  format: yaml
  label: cnpj.ai Estabelecimentos API
  slug: cnpj-ai-estabelecimentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-estabelecimentos-api-openapi.yml
- filename: cnpj-ai-estabelecimentos-fontes-api-openapi.yml
  format: yaml
  label: cnpj.ai estabelecimentos — fontes API
  slug: cnpj-ai-estabelecimentos-fontes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnpj-ai/openapi/cnpj-ai-estabelecimentos-fontes-api-openapi.yml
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
  domain: cnpj.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 21:59:43 2027 GMT
  host: cnpj.ai
  hsts: false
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
- cert_expires: Jan 28 21:59:43 2027 GMT
  host: api.cnpj.ai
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
name: cnpj.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for cnpj.ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: cnpj.ai
provider_slug: cnpj-ai
slug: cnpj-ai-domain-security
source_filename: cnpj-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cnpj.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:59:43 2027 GMT\n  hsts: false\n- host: api.cnpj.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 21:59:43 2027 GMT\n  hsts: null\ndomains:\n- domain: cnpj.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cnpj-ai/security/cnpj-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Company Data
- Brazil
- CNPJ
- Open Data
- Public Records
- Business Registry
- Compliance
- MCP
---
