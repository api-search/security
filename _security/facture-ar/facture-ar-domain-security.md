---
api_specs:
- filename: facture-ar-borradores-api-openapi.yml
  format: yaml
  label: Facturear Borradores API
  slug: facture-ar-borradores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-borradores-api-openapi.yml
- filename: facture-ar-cuits-api-openapi.yml
  format: yaml
  label: Facturear CUITs API
  slug: facture-ar-cuits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-cuits-api-openapi.yml
- filename: facture-ar-facturas-api-openapi.yml
  format: yaml
  label: Facturear Facturas API
  slug: facture-ar-facturas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-facturas-api-openapi.yml
- filename: facture-ar-importar-desde-arca-api-openapi.yml
  format: yaml
  label: Facturear Importar desde ARCA API
  slug: facture-ar-importar-desde-arca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-importar-desde-arca-api-openapi.yml
- filename: facture-ar-lotes-api-openapi.yml
  format: yaml
  label: Facturear Lotes API
  slug: facture-ar-lotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-lotes-api-openapi.yml
- filename: facture-ar-plantillas-api-openapi.yml
  format: yaml
  label: Facturear Plantillas API
  slug: facture-ar-plantillas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-plantillas-api-openapi.yml
- filename: facture-ar-reportes-api-openapi.yml
  format: yaml
  label: Facturear Reportes API
  slug: facture-ar-reportes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-reportes-api-openapi.yml
- filename: facture-ar-utilidades-api-openapi.yml
  format: yaml
  label: Facturear Utilidades API
  slug: facture-ar-utilidades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-utilidades-api-openapi.yml
- filename: facture-ar-webhooks-api-openapi.yml
  format: yaml
  label: Facturear Webhooks API
  slug: facture-ar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facture-ar/openapi/facture-ar-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: facture.ar
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 26 11:47:54 2027 GMT
  host: facture.ar
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 26 11:47:54 2027 GMT
  host: www.facture.ar
  hsts: true
  hsts_max_age: 63072000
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
name: Facturear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Facturear, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Facturear
provider_slug: facture-ar
slug: facture-ar-domain-security
source_filename: facture-ar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: facture.ar\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:47:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.facture.ar\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:47:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: facture.ar\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/facture-ar/security/facture-ar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Invoicing
- Argentina
- Software-as-a-Service
---
