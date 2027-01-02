---
api_specs:
- filename: falazuki-com-calculadoras-api-openapi.yml
  format: yaml
  label: FalaZuki Calculadoras API
  slug: falazuki-com-calculadoras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falazuki-com/openapi/falazuki-com-calculadoras-api-openapi.yml
- filename: falazuki-com-indicadores-api-openapi.yml
  format: yaml
  label: FalaZuki Indicadores API
  slug: falazuki-com-indicadores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falazuki-com/openapi/falazuki-com-indicadores-api-openapi.yml
- filename: falazuki-com-sal-rios-api-openapi.yml
  format: yaml
  label: FalaZuki Salários API
  slug: falazuki-com-sal-rios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falazuki-com/openapi/falazuki-com-sal-rios-api-openapi.yml
- filename: falazuki-com-sistema-api-openapi.yml
  format: yaml
  label: FalaZuki Sistema API
  slug: falazuki-com-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falazuki-com/openapi/falazuki-com-sistema-api-openapi.yml
- filename: falazuki-com-tabelas-api-openapi.yml
  format: yaml
  label: FalaZuki Tabelas API
  slug: falazuki-com-tabelas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falazuki-com/openapi/falazuki-com-tabelas-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: falazuki.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
hosts:
- cert_expires: Feb  2 12:59:15 2027 GMT
  host: falazuki.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  2 12:59:15 2027 GMT
  host: www.falazuki.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  2 12:59:15 2027 GMT
  host: api.falazuki.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FalaZuki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FalaZuki, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FalaZuki
provider_slug: falazuki-com
slug: falazuki-com-domain-security
source_filename: falazuki-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: falazuki.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:59:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.falazuki.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:59:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.falazuki.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:59:15 2027 GMT\n  hsts: null\ndomains:\n- domain: falazuki.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/falazuki-com/security/falazuki-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Calculator
- Brazil
- Personal Finance
- Tools
---
