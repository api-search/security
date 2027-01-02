---
api_specs:
- filename: boletinclaro-es-boletines-api-openapi.yml
  format: yaml
  label: Boletín Claro Boletines API
  slug: boletinclaro-es-boletines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boletinclaro-es/openapi/boletinclaro-es-boletines-api-openapi.yml
- filename: boletinclaro-es-c-digos-api-openapi.yml
  format: yaml
  label: Boletín Claro Códigos API
  slug: boletinclaro-es-c-digos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boletinclaro-es/openapi/boletinclaro-es-c-digos-api-openapi.yml
- filename: boletinclaro-es-dinero-p-blico-api-openapi.yml
  format: yaml
  label: Boletín Claro Dinero público API
  slug: boletinclaro-es-dinero-p-blico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boletinclaro-es/openapi/boletinclaro-es-dinero-p-blico-api-openapi.yml
- filename: boletinclaro-es-empresas-api-openapi.yml
  format: yaml
  label: Boletín Claro Empresas API
  slug: boletinclaro-es-empresas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boletinclaro-es/openapi/boletinclaro-es-empresas-api-openapi.yml
- filename: boletinclaro-es-referencia-api-openapi.yml
  format: yaml
  label: Boletín Claro Referencia API
  slug: boletinclaro-es-referencia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boletinclaro-es/openapi/boletinclaro-es-referencia-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: boletinclaro.es
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 20:56:06 2027 GMT
  host: boletinclaro.es
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boletín Claro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boletín Claro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Boletín Claro
provider_slug: boletinclaro-es
slug: boletinclaro-es-domain-security
source_filename: boletinclaro-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boletinclaro.es\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:56:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: boletinclaro.es\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boletinclaro-es/security/boletinclaro-es-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Alerts
- Spain
- Government
---
