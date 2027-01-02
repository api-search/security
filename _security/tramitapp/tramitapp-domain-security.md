---
api_specs:
- filename: tramitapp-documentos-api-openapi.yml
  format: yaml
  label: TramitApp Documentos API
  slug: tramitapp-documentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-documentos-api-openapi.yml
- filename: tramitapp-empleados-api-openapi.yml
  format: yaml
  label: TramitApp Empleados API
  slug: tramitapp-empleados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-empleados-api-openapi.yml
- filename: tramitapp-saldo-de-vacaciones-api-openapi.yml
  format: yaml
  label: TramitApp Saldo de Vacaciones API
  slug: tramitapp-saldo-de-vacaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-saldo-de-vacaciones-api-openapi.yml
- filename: tramitapp-sociedades-api-openapi.yml
  format: yaml
  label: TramitApp Sociedades API
  slug: tramitapp-sociedades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-sociedades-api-openapi.yml
- filename: tramitapp-tr-mites-api-openapi.yml
  format: yaml
  label: TramitApp Trámites API
  slug: tramitapp-tr-mites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-tr-mites-api-openapi.yml
- filename: tramitapp-turnos-y-horarios-api-openapi.yml
  format: yaml
  label: TramitApp Turnos y horarios API
  slug: tramitapp-turnos-y-horarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tramitapp/openapi/tramitapp-turnos-y-horarios-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tramitapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.tramitapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: rrhh.tramitapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TramitApp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TramitApp, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TramitApp
provider_slug: tramitapp
slug: tramitapp-domain-security
source_filename: tramitapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tramitapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rrhh.tramitapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tramitapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tramitapp/security/tramitapp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Software-as-a-Service
- Payroll
- Time Tracking
- Spanish
---
