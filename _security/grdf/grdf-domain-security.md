---
api_specs:
- filename: grdf-catalog-api-openapi.yml
  format: yaml
  label: GRDF Catalog API
  slug: grdf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-catalog-api-openapi.yml
- filename: grdf-dataset-api-openapi.yml
  format: yaml
  label: GRDF Dataset API
  slug: grdf-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-dataset-api-openapi.yml
- filename: grdf-donn-es-contractuelles-api-openapi.yml
  format: yaml
  label: GRDF Données contractuelles API
  slug: grdf-donn-es-contractuelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-contractuelles-api-openapi.yml
- filename: grdf-donn-es-d-injection-api-openapi.yml
  format: yaml
  label: GRDF Données d'injection API
  slug: grdf-donn-es-d-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-d-injection-api-openapi.yml
- filename: grdf-donn-es-de-consommation-api-openapi.yml
  format: yaml
  label: GRDF Données de consommation API
  slug: grdf-donn-es-de-consommation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-de-consommation-api-openapi.yml
- filename: grdf-donn-es-techniques-api-openapi.yml
  format: yaml
  label: GRDF Données techniques API
  slug: grdf-donn-es-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-techniques-api-openapi.yml
- filename: grdf-droits-d-acc-s-api-openapi.yml
  format: yaml
  label: GRDF Droits d'accès API
  slug: grdf-droits-d-acc-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-droits-d-acc-s-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: grdf.fr
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: www.grdf.fr
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: sites.grdf.fr
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 14:44:15 2027 GMT
  host: opendata.grdf.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GRDF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GRDF, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GRDF
provider_slug: grdf
slug: grdf-domain-security
source_filename: grdf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.grdf.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: null\n- host: sites.grdf.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\n- host: opendata.grdf.fr\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:44:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: grdf.fr\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grdf/security/grdf-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Natural Gas
- Utilities
- Smart Metering
- Open Data
- Consumption Data
- France
---
