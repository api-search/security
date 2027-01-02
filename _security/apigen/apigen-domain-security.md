---
api_specs:
- filename: apigen-connectors-api-openapi.yml
  format: yaml
  label: APIGen Connectors API
  slug: apigen-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-connectors-api-openapi.yml
- filename: apigen-deployments-api-openapi.yml
  format: yaml
  label: APIGen Deployments API
  slug: apigen-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-deployments-api-openapi.yml
- filename: apigen-endpoints-api-openapi.yml
  format: yaml
  label: APIGen Endpoints API
  slug: apigen-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-endpoints-api-openapi.yml
- filename: apigen-projects-api-openapi.yml
  format: yaml
  label: APIGen Projects API
  slug: apigen-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-projects-api-openapi.yml
- filename: apigen-schemas-api-openapi.yml
  format: yaml
  label: APIGen Schemas API
  slug: apigen-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-schemas-api-openapi.yml
- filename: apigen-tests-api-openapi.yml
  format: yaml
  label: APIGen Tests API
  slug: apigen-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-tests-api-openapi.yml
- filename: apigen-tokens-api-openapi.yml
  format: yaml
  label: APIGen Tokens API
  slug: apigen-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-tokens-api-openapi.yml
- filename: apigen-users-api-openapi.yml
  format: yaml
  label: APIGen Users API
  slug: apigen-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apigen/openapi/apigen-users-api-openapi.yml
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
  domain: apigen.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 08:52:40 2027 GMT
  host: apigen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 08:52:40 2027 GMT
  host: api.apigen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: APIGen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APIGen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: APIGen
provider_slug: apigen
slug: apigen-domain-security
source_filename: apigen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apigen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:52:40 2027 GMT\n  hsts: null\n- host: api.apigen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 08:52:40 2027 GMT\n  hsts: null\ndomains:\n- domain: apigen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apigen/security/apigen-domain-security.yml
summary_line: TLSv1.3
tags:
- Code
- Documentation
- Generation
- Open Source
- PHP
---
