---
api_specs:
- filename: trefle-distributions-api-openapi.yml
  format: yaml
  label: Trefle Distributions API
  slug: trefle-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-distributions-api-openapi.yml
- filename: trefle-division-classes-api-openapi.yml
  format: yaml
  label: Trefle Division Classes API
  slug: trefle-division-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-division-classes-api-openapi.yml
- filename: trefle-division-orders-api-openapi.yml
  format: yaml
  label: Trefle Division Orders API
  slug: trefle-division-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-division-orders-api-openapi.yml
- filename: trefle-divisions-api-openapi.yml
  format: yaml
  label: Trefle Divisions API
  slug: trefle-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-divisions-api-openapi.yml
- filename: trefle-families-api-openapi.yml
  format: yaml
  label: Trefle Families API
  slug: trefle-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-families-api-openapi.yml
- filename: trefle-genus-api-openapi.yml
  format: yaml
  label: Trefle Genus API
  slug: trefle-genus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-genus-api-openapi.yml
- filename: trefle-kingdoms-api-openapi.yml
  format: yaml
  label: Trefle Kingdoms API
  slug: trefle-kingdoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-kingdoms-api-openapi.yml
- filename: trefle-plants-api-openapi.yml
  format: yaml
  label: Trefle Plants API
  slug: trefle-plants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-plants-api-openapi.yml
- filename: trefle-species-api-openapi.yml
  format: yaml
  label: Trefle Species API
  slug: trefle-species-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-species-api-openapi.yml
- filename: trefle-subkingdoms-api-openapi.yml
  format: yaml
  label: Trefle Subkingdoms API
  slug: trefle-subkingdoms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trefle/openapi/trefle-subkingdoms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trefle.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 19:44:25 2027 GMT
  host: trefle.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trefle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trefle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trefle
provider_slug: trefle
slug: trefle-domain-security
source_filename: trefle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trefle.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 19:44:25 2027 GMT\n  hsts: false\ndomains:\n- domain: trefle.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trefle/security/trefle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agriculture
- Botany
- Open Data
- Plants
- Science
---
