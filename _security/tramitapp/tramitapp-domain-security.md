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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: tramitapp.com
  spf: true
hosts:
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: www.tramitapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TramitApp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TramitApp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TramitApp
provider_slug: tramitapp
slug: tramitapp-domain-security
source_filename: tramitapp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tramitapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tramitapp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tramitapp/security/tramitapp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Software-as-a-Service
- Payroll
- Time Tracking
- Spanish
---
