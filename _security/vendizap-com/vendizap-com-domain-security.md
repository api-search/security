---
api_specs:
- filename: vendizap-com-categorias-api-openapi.yml
  format: yaml
  label: Vendizap Categorias API
  slug: vendizap-com-categorias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-categorias-api-openapi.yml
- filename: vendizap-com-descontos-progressivos-api-openapi.yml
  format: yaml
  label: Vendizap Descontos Progressivos API
  slug: vendizap-com-descontos-progressivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-descontos-progressivos-api-openapi.yml
- filename: vendizap-com-estoque-api-openapi.yml
  format: yaml
  label: Vendizap Estoque API
  slug: vendizap-com-estoque-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-estoque-api-openapi.yml
- filename: vendizap-com-pedidos-api-openapi.yml
  format: yaml
  label: Vendizap Pedidos API
  slug: vendizap-com-pedidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-pedidos-api-openapi.yml
- filename: vendizap-com-produto-combinacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Combinações API
  slug: vendizap-com-produto-combinacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-combinacoes-api-openapi.yml
- filename: vendizap-com-produto-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variações API
  slug: vendizap-com-produto-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variacoes-api-openapi.yml
- filename: vendizap-com-produto-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Produto Variáveis API
  slug: vendizap-com-produto-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produto-variaveis-api-openapi.yml
- filename: vendizap-com-produtos-api-openapi.yml
  format: yaml
  label: Vendizap Produtos API
  slug: vendizap-com-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-produtos-api-openapi.yml
- filename: vendizap-com-usuario-api-openapi.yml
  format: yaml
  label: Vendizap Usuário API
  slug: vendizap-com-usuario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-usuario-api-openapi.yml
- filename: vendizap-com-variacoes-api-openapi.yml
  format: yaml
  label: Vendizap Variações API
  slug: vendizap-com-variacoes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variacoes-api-openapi.yml
- filename: vendizap-com-variaveis-api-openapi.yml
  format: yaml
  label: Vendizap Variáveis API
  slug: vendizap-com-variaveis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vendizap-com/openapi/vendizap-com-variaveis-api-openapi.yml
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
  domain: vendizap.com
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
- cert_expires: Jan 30 02:10:54 2027 GMT
  host: vendizap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 02:10:54 2027 GMT
  host: api-docs.vendizap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 02:10:54 2027 GMT
  host: app.vendizap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vendizap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vendizap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vendizap
provider_slug: vendizap-com
slug: vendizap-com-domain-security
source_filename: vendizap-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vendizap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:10:54 2027 GMT\n  hsts: false\n- host: api-docs.vendizap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:10:54 2027 GMT\n  hsts: false\n- host: app.vendizap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:10:54 2027 GMT\n  hsts: false\ndomains:\n- domain: vendizap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vendizap-com/security/vendizap-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- E-Commerce
- WhatsApp commerce
- digital catalog
---
