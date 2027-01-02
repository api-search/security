---
api_specs:
- filename: eurostat-async-api-openapi.yml
  format: yaml
  label: Eurostat Async API
  slug: eurostat-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-async-api-openapi.yml
- filename: eurostat-catalogue-queries-api-openapi.yml
  format: yaml
  label: Eurostat Catalogue queries API
  slug: eurostat-catalogue-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-catalogue-queries-api-openapi.yml
- filename: eurostat-sdmx-2-1-data-queries-api-openapi.yml
  format: yaml
  label: Eurostat SDMX 2.1 Data queries API
  slug: eurostat-sdmx-2-1-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-sdmx-2-1-data-queries-api-openapi.yml
- filename: eurostat-sdmx-2-1-navigation-structure-queries-api-openapi.yml
  format: yaml
  label: Eurostat SDMX 2.1 Navigation Structure queries API
  slug: eurostat-sdmx-2-1-navigation-structure-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-sdmx-2-1-navigation-structure-queries-api-openapi.yml
- filename: eurostat-sdmx-2-1-structure-queries-api-openapi.yml
  format: yaml
  label: Eurostat SDMX 2.1 Structure queries API
  slug: eurostat-sdmx-2-1-structure-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-sdmx-2-1-structure-queries-api-openapi.yml
- filename: eurostat-sdmx-3-0-data-queries-api-openapi.yml
  format: yaml
  label: Eurostat SDMX 3.0 Data queries API
  slug: eurostat-sdmx-3-0-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-sdmx-3-0-data-queries-api-openapi.yml
- filename: eurostat-sdmx-3-0-structure-queries-api-openapi.yml
  format: yaml
  label: Eurostat SDMX 3.0 Structure queries API
  slug: eurostat-sdmx-3-0-structure-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-sdmx-3-0-structure-queries-api-openapi.yml
- filename: eurostat-statistics-data-queries-api-openapi.yml
  format: yaml
  label: Eurostat Statistics data queries API
  slug: eurostat-statistics-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eurostat/openapi/eurostat-statistics-data-queries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: europa.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 08:31:04 2027 GMT
  host: ec.europa.eu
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
name: Eurostat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eurostat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Eurostat
provider_slug: eurostat
slug: eurostat-domain-security
source_filename: eurostat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ec.europa.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:31:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: europa.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eurostat/security/eurostat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Statistics
- European Union
- Open Data
- Demographics
- Economy
- Trade
- Agriculture
- Transport
- Environment
- SDMX
- Government Data
---
