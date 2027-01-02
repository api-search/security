---
api_specs:
- filename: brick-actuation-api-openapi.yml
  format: yaml
  label: BRICK Schema Actuation API
  slug: brick-actuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-actuation-api-openapi.yml
- filename: brick-auth-api-openapi.yml
  format: yaml
  label: BRICK Schema Auth API
  slug: brick-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-auth-api-openapi.yml
- filename: brick-brickapi-api-openapi.yml
  format: yaml
  label: BRICK Schema Brickapi API
  slug: brick-brickapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-brickapi-api-openapi.yml
- filename: brick-data-api-openapi.yml
  format: yaml
  label: BRICK Schema Data API
  slug: brick-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-data-api-openapi.yml
- filename: brick-entities-api-openapi.yml
  format: yaml
  label: BRICK Schema Entities API
  slug: brick-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-entities-api-openapi.yml
- filename: brick-raw-queries-api-openapi.yml
  format: yaml
  label: BRICK Schema Raw Queries API
  slug: brick-raw-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brick/openapi/brick-raw-queries-api-openapi.yml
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
  domain: brickschema.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 07:09:21 2027 GMT
  host: brickschema.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BRICK Schema Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BRICK Schema, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: BRICK Schema
provider_slug: brick
slug: brick-domain-security
source_filename: brick-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brickschema.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 07:09:21 2027 GMT\n  hsts: false\ndomains:\n- domain: brickschema.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brick/security/brick-domain-security.yml
summary_line: TLSv1.3
tags:
- Building Information Modeling
- BIM
- Smart Buildings
- Ontology
- Semantic Web
- IoT
- HVAC
- Energy Management
---
