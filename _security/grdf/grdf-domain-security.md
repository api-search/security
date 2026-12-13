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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: grdf.fr
  spf: true
hosts:
- cert_expires: Dec 11 23:59:59 2026 GMT
  host: grdf.fr
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GRDF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GRDF, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GRDF
provider_slug: grdf
slug: grdf-domain-security
source_filename: grdf-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grdf.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 11 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: grdf.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grdf/security/grdf-domain-security.yml
summary_line: TLSv1.3 · DMARC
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
