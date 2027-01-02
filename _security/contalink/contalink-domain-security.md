---
api_specs:
- filename: contalink-balanza-de-comprobaci-n-api-openapi.yml
  format: yaml
  label: Contalink Balanza de comprobación API
  slug: contalink-balanza-de-comprobaci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-balanza-de-comprobaci-n-api-openapi.yml
- filename: contalink-cargar-un-documento-fiscal-api-openapi.yml
  format: yaml
  label: Contalink Cargar un documento fiscal API
  slug: contalink-cargar-un-documento-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-cargar-un-documento-fiscal-api-openapi.yml
- filename: contalink-conciliaci-n-api-openapi.yml
  format: yaml
  label: Contalink Conciliación API
  slug: contalink-conciliaci-n-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-conciliaci-n-api-openapi.yml
- filename: contalink-listado-de-documentos-fiscales-api-openapi.yml
  format: yaml
  label: Contalink Listado de documentos fiscales API
  slug: contalink-listado-de-documentos-fiscales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-listado-de-documentos-fiscales-api-openapi.yml
- filename: contalink-movimientos-bancarios-api-openapi.yml
  format: yaml
  label: Contalink Movimientos bancarios API
  slug: contalink-movimientos-bancarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-movimientos-bancarios-api-openapi.yml
- filename: contalink-p-lizas-manuales-api-openapi.yml
  format: yaml
  label: Contalink Pólizas manuales API
  slug: contalink-p-lizas-manuales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-p-lizas-manuales-api-openapi.yml
- filename: contalink-saldo-de-una-cuenta-api-openapi.yml
  format: yaml
  label: Contalink Saldo de una cuenta API
  slug: contalink-saldo-de-una-cuenta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-saldo-de-una-cuenta-api-openapi.yml
- filename: contalink-status-de-documentos-fiscales-api-openapi.yml
  format: yaml
  label: Contalink Status de documentos fiscales API
  slug: contalink-status-de-documentos-fiscales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contalink/openapi/contalink-status-de-documentos-fiscales-api-openapi.yml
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
  dnssec_validated: false
  domain: contalink.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 20 20:47:30 2027 GMT
  host: contalink.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 20:28:18 2027 GMT
  host: apidocs.contalink.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 23 17:55:00 2027 GMT
  host: 794lol2h95.execute-api.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Contalink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contalink, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Contalink
provider_slug: contalink
slug: contalink-domain-security
source_filename: contalink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: contalink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:47:30 2027 GMT\n  hsts: false\n- host: apidocs.contalink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:28:18 2027 GMT\n  hsts: false\n- host: 794lol2h95.execute-api.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 17:55:00 2027 GMT\n  hsts: null\ndomains:\n- domain: contalink.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n \
  \ dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contalink/security/contalink-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Accounting
- Bookkeeping
- Payroll
- Tax
- Fintech
- Invoicing
- CFDI
- Mexico
- Software-as-a-Service
---
