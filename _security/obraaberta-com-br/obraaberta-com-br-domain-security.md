---
api_specs:
- filename: obraaberta-com-br-construtoras-api-openapi.yml
  format: yaml
  label: ObraAberta Construtoras API
  slug: obraaberta-com-br-construtoras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-construtoras-api-openapi.yml
- filename: obraaberta-com-br-dados-api-openapi.yml
  format: yaml
  label: ObraAberta Dados API
  slug: obraaberta-com-br-dados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-dados-api-openapi.yml
- filename: obraaberta-com-br-metabuscador-api-openapi.yml
  format: yaml
  label: ObraAberta Metabuscador API
  slug: obraaberta-com-br-metabuscador-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-metabuscador-api-openapi.yml
- filename: obraaberta-com-br-partner-api-api-openapi.yml
  format: yaml
  label: ObraAberta Partner API
  slug: obraaberta-com-br-partner-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-partner-api-api-openapi.yml
- filename: obraaberta-com-br-projetos-api-openapi.yml
  format: yaml
  label: ObraAberta Projetos API
  slug: obraaberta-com-br-projetos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-projetos-api-openapi.yml
- filename: obraaberta-com-br-sistema-api-openapi.yml
  format: yaml
  label: ObraAberta Sistema API
  slug: obraaberta-com-br-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-sistema-api-openapi.yml
- filename: obraaberta-com-br-transpar-ncia-condominial-api-openapi.yml
  format: yaml
  label: ObraAberta Transparência condominial API
  slug: obraaberta-com-br-transpar-ncia-condominial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obraaberta-com-br/openapi/obraaberta-com-br-transpar-ncia-condominial-api-openapi.yml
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
  domain: obraaberta.com.br
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 10:31:41 2027 GMT
  host: obraaberta.com.br
  hsts: true
  hsts_max_age: 31536000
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
name: ObraAberta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ObraAberta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ObraAberta
provider_slug: obraaberta-com-br
slug: obraaberta-com-br-domain-security
source_filename: obraaberta-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obraaberta.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 10:31:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: obraaberta.com.br\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obraaberta-com-br/security/obraaberta-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Construction
- Transparency
- Brazil
- Real Estate
- Public Data
---
