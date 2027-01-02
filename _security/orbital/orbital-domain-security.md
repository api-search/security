---
api_specs:
- filename: orbital-caches-api-openapi.yml
  format: yaml
  label: Orbital Caches API
  slug: orbital-caches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-caches-api-openapi.yml
- filename: orbital-connections-api-openapi.yml
  format: yaml
  label: Orbital Connections API
  slug: orbital-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-connections-api-openapi.yml
- filename: orbital-schemas-api-openapi.yml
  format: yaml
  label: Orbital Schemas API
  slug: orbital-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-schemas-api-openapi.yml
- filename: orbital-services-api-openapi.yml
  format: yaml
  label: Orbital Services API
  slug: orbital-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-services-api-openapi.yml
- filename: orbital-taxiql-api-openapi.yml
  format: yaml
  label: Orbital Taxiql API
  slug: orbital-taxiql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-taxiql-api-openapi.yml
- filename: orbital-types-api-openapi.yml
  format: yaml
  label: Orbital Types API
  slug: orbital-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbital/openapi/orbital-types-api-openapi.yml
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
  domain: orbitalhq.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 01:13:47 2027 GMT
  host: orbitalhq.com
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
name: Orbital Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orbital, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Orbital
provider_slug: orbital
slug: orbital-domain-security
source_filename: orbital-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orbitalhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: orbitalhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orbital/security/orbital-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Gateways
---
