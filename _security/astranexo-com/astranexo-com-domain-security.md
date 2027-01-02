---
api_specs:
- filename: astranexo-com-archivo-api-openapi.yml
  format: yaml
  label: Astranexo Archivo API
  slug: astranexo-com-archivo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-archivo-api-openapi.yml
- filename: astranexo-com-cat-logos-api-openapi.yml
  format: yaml
  label: Astranexo Catálogos API
  slug: astranexo-com-cat-logos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-cat-logos-api-openapi.yml
- filename: astranexo-com-claves-api-api-openapi.yml
  format: yaml
  label: Astranexo Claves API
  slug: astranexo-com-claves-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-claves-api-api-openapi.yml
- filename: astranexo-com-cuenta-y-uso-api-openapi.yml
  format: yaml
  label: Astranexo Cuenta y uso API
  slug: astranexo-com-cuenta-y-uso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-cuenta-y-uso-api-openapi.yml
- filename: astranexo-com-documentos-api-openapi.yml
  format: yaml
  label: Astranexo Documentos API
  slug: astranexo-com-documentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-documentos-api-openapi.yml
- filename: astranexo-com-estado-api-openapi.yml
  format: yaml
  label: Astranexo Estado API
  slug: astranexo-com-estado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-estado-api-openapi.yml
- filename: astranexo-com-hacienda-api-openapi.yml
  format: yaml
  label: Astranexo Hacienda API
  slug: astranexo-com-hacienda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-hacienda-api-openapi.yml
- filename: astranexo-com-mensajes-receptor-api-openapi.yml
  format: yaml
  label: Astranexo Mensajes receptor API
  slug: astranexo-com-mensajes-receptor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-mensajes-receptor-api-openapi.yml
- filename: astranexo-com-organizaciones-api-openapi.yml
  format: yaml
  label: Astranexo Organizaciones API
  slug: astranexo-com-organizaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-organizaciones-api-openapi.yml
- filename: astranexo-com-receptores-api-openapi.yml
  format: yaml
  label: Astranexo Receptores API
  slug: astranexo-com-receptores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-receptores-api-openapi.yml
- filename: astranexo-com-tipo-de-cambio-api-openapi.yml
  format: yaml
  label: Astranexo Tipo de cambio API
  slug: astranexo-com-tipo-de-cambio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-tipo-de-cambio-api-openapi.yml
- filename: astranexo-com-webhooks-api-openapi.yml
  format: yaml
  label: Astranexo Webhooks API
  slug: astranexo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astranexo-com/openapi/astranexo-com-webhooks-api-openapi.yml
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
  domain: astranexo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 02:57:56 2027 GMT
  host: astranexo.com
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
- cert_expires: Mar 16 02:57:56 2027 GMT
  host: aster.astranexo.com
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
name: Astranexo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Astranexo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Astranexo
provider_slug: astranexo-com
slug: astranexo-com-domain-security
source_filename: astranexo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: astranexo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:57:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aster.astranexo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 02:57:56 2027 GMT\n  hsts: null\ndomains:\n- domain: astranexo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/astranexo-com/security/astranexo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software
- Business
- Software-as-a-Service
- Spanish
- CRM
---
