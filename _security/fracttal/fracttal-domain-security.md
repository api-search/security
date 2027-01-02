---
api_specs:
- filename: fracttal-activos-api-openapi.yml
  format: yaml
  label: Fracttal Activos API
  slug: fracttal-activos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-activos-api-openapi.yml
- filename: fracttal-almacenes-api-openapi.yml
  format: yaml
  label: Fracttal Almacenes API
  slug: fracttal-almacenes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-almacenes-api-openapi.yml
- filename: fracttal-compania-api-openapi.yml
  format: yaml
  label: Fracttal Compañía API
  slug: fracttal-compania-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-compania-api-openapi.yml
- filename: fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
  format: yaml
  label: Fracttal Estadistica De Ejecucion De Un Dag API
  slug: fracttal-estadistica-de-ejecucion-de-un-dag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-estadistica-de-ejecucion-de-un-dag-api-openapi.yml
- filename: fracttal-medidores-api-openapi.yml
  format: yaml
  label: Fracttal Medidores API
  slug: fracttal-medidores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-medidores-api-openapi.yml
- filename: fracttal-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Fracttal New Endpoint 1 API
  slug: fracttal-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-new-endpoint-1-api-openapi.yml
- filename: fracttal-ordenes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Órdenes de trabajo API
  slug: fracttal-ordenes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-ordenes-de-trabajo-api-openapi.yml
- filename: fracttal-presupuesto-api-openapi.yml
  format: yaml
  label: Fracttal Presupuesto API
  slug: fracttal-presupuesto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-presupuesto-api-openapi.yml
- filename: fracttal-recursos-humanos-api-openapi.yml
  format: yaml
  label: Fracttal Recursos humanos API
  slug: fracttal-recursos-humanos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-recursos-humanos-api-openapi.yml
- filename: fracttal-solicitudes-de-material-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de material API
  slug: fracttal-solicitudes-de-material-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-material-api-openapi.yml
- filename: fracttal-solicitudes-de-trabajo-api-openapi.yml
  format: yaml
  label: Fracttal Solicitudes de trabajo API
  slug: fracttal-solicitudes-de-trabajo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-solicitudes-de-trabajo-api-openapi.yml
- filename: fracttal-tareas-api-openapi.yml
  format: yaml
  label: Fracttal Tareas API
  slug: fracttal-tareas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-tareas-api-openapi.yml
- filename: fracttal-terceros-api-openapi.yml
  format: yaml
  label: Fracttal Terceros API
  slug: fracttal-terceros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-terceros-api-openapi.yml
- filename: fracttal-transversal-api-openapi.yml
  format: yaml
  label: Fracttal Transversal API
  slug: fracttal-transversal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fracttal/openapi/fracttal-transversal-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fracttal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 22:26:01 2027 GMT
  host: www.fracttal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: app.fracttal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fracttal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fracttal, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fracttal
provider_slug: fracttal
slug: fracttal-domain-security
source_filename: fracttal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fracttal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:26:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.fracttal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fracttal.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fracttal/security/fracttal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Maintenance
- Artificial Intelligence
- IoT
- Asset Management
---
