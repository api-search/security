---
api_specs:
- filename: sudrel-com-br-conta-api-openapi.yml
  format: yaml
  label: Sudrel Conta API
  slug: sudrel-com-br-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-conta-api-openapi.yml
- filename: sudrel-com-br-conting-ncia-da-nf-e-api-openapi.yml
  format: yaml
  label: Sudrel Contingência da NF-e API
  slug: sudrel-com-br-conting-ncia-da-nf-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-conting-ncia-da-nf-e-api-openapi.yml
- filename: sudrel-com-br-documentos-api-openapi.yml
  format: yaml
  label: Sudrel Documentos API
  slug: sudrel-com-br-documentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-documentos-api-openapi.yml
- filename: sudrel-com-br-emiss-o-de-dc-e-api-openapi.yml
  format: yaml
  label: Sudrel Emissão de DC-e API
  slug: sudrel-com-br-emiss-o-de-dc-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-emiss-o-de-dc-e-api-openapi.yml
- filename: sudrel-com-br-emiss-o-de-nf-e-api-openapi.yml
  format: yaml
  label: Sudrel Emissão de NF-e API
  slug: sudrel-com-br-emiss-o-de-nf-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-emiss-o-de-nf-e-api-openapi.yml
- filename: sudrel-com-br-emiss-o-de-nfc-e-api-openapi.yml
  format: yaml
  label: Sudrel Emissão de NFC-e API
  slug: sudrel-com-br-emiss-o-de-nfc-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-emiss-o-de-nfc-e-api-openapi.yml
- filename: sudrel-com-br-emiss-o-de-nfs-e-api-openapi.yml
  format: yaml
  label: Sudrel Emissão de NFS-e API
  slug: sudrel-com-br-emiss-o-de-nfs-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-emiss-o-de-nfs-e-api-openapi.yml
- filename: sudrel-com-br-emiss-o-em-lote-api-openapi.yml
  format: yaml
  label: Sudrel Emissão em lote API
  slug: sudrel-com-br-emiss-o-em-lote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-emiss-o-em-lote-api-openapi.yml
- filename: sudrel-com-br-empresas-api-openapi.yml
  format: yaml
  label: Sudrel Empresas API
  slug: sudrel-com-br-empresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-empresas-api-openapi.yml
- filename: sudrel-com-br-eventos-api-openapi.yml
  format: yaml
  label: Sudrel Eventos API
  slug: sudrel-com-br-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-eventos-api-openapi.yml
- filename: sudrel-com-br-produtos-e-motor-fiscal-api-openapi.yml
  format: yaml
  label: Sudrel Produtos e motor fiscal API
  slug: sudrel-com-br-produtos-e-motor-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-produtos-e-motor-fiscal-api-openapi.yml
- filename: sudrel-com-br-webhooks-api-openapi.yml
  format: yaml
  label: Sudrel Webhooks API
  slug: sudrel-com-br-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sudrel-com-br/openapi/sudrel-com-br-webhooks-api-openapi.yml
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
  domain: sudrel.com.br
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 21:28:49 2027 GMT
  host: sudrel.com.br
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
- cert_expires: Feb  8 19:00:08 2027 GMT
  host: api.sudrel.com.br
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sudrel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sudrel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sudrel
provider_slug: sudrel-com-br
slug: sudrel-com-br-domain-security
source_filename: sudrel-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sudrel.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 21:28:49 2027 GMT\n  hsts: false\n- host: api.sudrel.com.br\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:00:08 2027 GMT\n  hsts: null\ndomains:\n- domain: sudrel.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sudrel-com-br/security/sudrel-com-br-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Invoicing
- Brazil
- Software-as-a-Service
---
