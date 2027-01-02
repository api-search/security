---
api_specs:
- filename: propecto-eu-aides-api-openapi.yml
  format: yaml
  label: Propecto Aides API
  slug: propecto-eu-aides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-aides-api-openapi.yml
- filename: propecto-eu-documents-api-openapi.yml
  format: yaml
  label: Propecto Documents API
  slug: propecto-eu-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-documents-api-openapi.yml
- filename: propecto-eu-march-s-publics-api-openapi.yml
  format: yaml
  label: Propecto Marchés publics API
  slug: propecto-eu-march-s-publics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-march-s-publics-api-openapi.yml
- filename: propecto-eu-marques-api-openapi.yml
  format: yaml
  label: Propecto Marques API
  slug: propecto-eu-marques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-marques-api-openapi.yml
- filename: propecto-eu-service-api-openapi.yml
  format: yaml
  label: Propecto Service API
  slug: propecto-eu-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-service-api-openapi.yml
- filename: propecto-eu-soci-t-s-api-openapi.yml
  format: yaml
  label: Propecto Sociétés API
  slug: propecto-eu-soci-t-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propecto-eu/openapi/propecto-eu-soci-t-s-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: propecto.eu
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 08:17:09 2027 GMT
  host: www.propecto.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 22:34:33 2027 GMT
  host: api.propecto.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Propecto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Propecto, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Propecto
provider_slug: propecto-eu
slug: propecto-eu-domain-security
source_filename: propecto-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.propecto.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 08:17:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.propecto.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 22:34:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: propecto.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/propecto-eu/security/propecto-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Business Intelligence
- Directory
- Market Data
- French
- B2B
---
