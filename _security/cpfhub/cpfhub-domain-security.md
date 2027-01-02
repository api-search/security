---
api_specs:
- filename: cpfhub-assinatura-eletronica-api-openapi.yml
  format: yaml
  label: CPFHub Assinatura Eletrônica API
  slug: cpfhub-assinatura-eletronica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-assinatura-eletronica-api-openapi.yml
- filename: cpfhub-cnpj-api-openapi.yml
  format: yaml
  label: CPFHub CNPJ API
  slug: cpfhub-cnpj-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cnpj-api-openapi.yml
- filename: cpfhub-consulta-em-lote-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Lote API
  slug: cpfhub-consulta-em-lote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-lote-api-openapi.yml
- filename: cpfhub-consulta-em-tempo-real-api-openapi.yml
  format: yaml
  label: CPFHub Consulta em Tempo Real API
  slug: cpfhub-consulta-em-tempo-real-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-consulta-em-tempo-real-api-openapi.yml
- filename: cpfhub-cpf-api-openapi.yml
  format: yaml
  label: CPFHub CPF API
  slug: cpfhub-cpf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-cpf-api-openapi.yml
- filename: cpfhub-quota-api-openapi.yml
  format: yaml
  label: CPFHub Quota API
  slug: cpfhub-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-quota-api-openapi.yml
- filename: cpfhub-verificacao-de-identidade-api-openapi.yml
  format: yaml
  label: CPFHub Verificação de Identidade API
  slug: cpfhub-verificacao-de-identidade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cpfhub/openapi/cpfhub-verificacao-de-identidade-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cpfhub.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 06:34:18 2027 GMT
  host: www.cpfhub.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 11:41:12 2027 GMT
  host: api.cpfhub.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CPFHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CPFHub, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CPFHub
provider_slug: cpfhub
slug: cpfhub-domain-security
source_filename: cpfhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cpfhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:34:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cpfhub.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 11:41:12 2027 GMT\n  hsts: null\ndomains:\n- domain: cpfhub.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cpfhub/security/cpfhub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- CPF
- CNPJ
- Brazil
- KYC
- Fraud Prevention
- E-Signature
- Age Verification
- DATA LOOKUP
- MCP
- Public APIs
---
