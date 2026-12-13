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
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: fracttal.com
  spf: true
hosts:
- cert_expires: Jan  8 21:52:23 2027 GMT
  host: www.fracttal.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fracttal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fracttal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fracttal
provider_slug: fracttal
slug: fracttal-domain-security
source_filename: fracttal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fracttal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 21:52:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fracttal.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fracttal/security/fracttal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Maintenance
- Artificial Intelligence
- IoT
- Asset Management
---
