---
api_specs:
- filename: atmospore-pollen-forecasts-pollen-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen API
  slug: atmospore-pollen-forecasts-pollen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-api-openapi.yml
- filename: atmospore-pollen-forecasts-pollen-area-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen Area API
  slug: atmospore-pollen-forecasts-pollen-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-area-api-openapi.yml
- filename: atmospore-pollen-forecasts-pollen-top-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Pollen Top API
  slug: atmospore-pollen-forecasts-pollen-top-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-pollen-top-api-openapi.yml
- filename: atmospore-pollen-forecasts-species-api-openapi.yml
  format: yaml
  label: Atmospore Pollen Forecasts Species API
  slug: atmospore-pollen-forecasts-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atmospore-pollen-forecasts/openapi/atmospore-pollen-forecasts-species-api-openapi.yml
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
  domain: atmospore.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pollenapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: atmospore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: mcp.atmospore.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: pollenapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Atmospore Pollen Forecasts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atmospore Pollen Forecasts, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Atmospore Pollen Forecasts
provider_slug: atmospore-pollen-forecasts
slug: atmospore-pollen-forecasts-domain-security
source_filename: atmospore-pollen-forecasts-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atmospore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: false\n- host: mcp.atmospore.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: false\n- host: pollenapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: atmospore.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pollenapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf:\
  \ false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atmospore-pollen-forecasts/security/atmospore-pollen-forecasts-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Weather
- Pollen
- Allergy
- Environmental Data
- Health
- Geospatial
- Forecasting
- Smart Home
- MCP
- OpenAPI
- Norway
- Climate
---
