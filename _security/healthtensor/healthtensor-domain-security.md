---
api_specs:
- filename: healthtensor-customers-api-openapi.yml
  format: yaml
  label: Regard Customers API
  slug: healthtensor-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-customers-api-openapi.yml
- filename: healthtensor-dragon-copilot-api-openapi.yml
  format: yaml
  label: Regard Dragon Copilot API
  slug: healthtensor-dragon-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-dragon-copilot-api-openapi.yml
- filename: healthtensor-emr-auth-api-openapi.yml
  format: yaml
  label: Regard Emr Auth API
  slug: healthtensor-emr-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-emr-auth-api-openapi.yml
- filename: healthtensor-hcc-mapping-api-openapi.yml
  format: yaml
  label: Regard Hcc Mapping API
  slug: healthtensor-hcc-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-hcc-mapping-api-openapi.yml
- filename: healthtensor-internal-api-openapi.yml
  format: yaml
  label: Regard Internal API
  slug: healthtensor-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-api-openapi.yml
- filename: healthtensor-internal-review-api-openapi.yml
  format: yaml
  label: Regard Internal Review API
  slug: healthtensor-internal-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-internal-review-api-openapi.yml
- filename: healthtensor-outpatient-api-openapi.yml
  format: yaml
  label: Regard Outpatient API
  slug: healthtensor-outpatient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-outpatient-api-openapi.yml
- filename: healthtensor-patient-hccs-api-openapi.yml
  format: yaml
  label: Regard Patient Hccs API
  slug: healthtensor-patient-hccs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patient-hccs-api-openapi.yml
- filename: healthtensor-patients-api-openapi.yml
  format: yaml
  label: Regard Patients API
  slug: healthtensor-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-patients-api-openapi.yml
- filename: healthtensor-health-check-api-openapi.yml
  format: yaml
  label: Regard Health Check API
  slug: healthtensor-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/healthtensor/openapi/healthtensor-health-check-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: regard.com
  spf: true
hosts:
- cert_expires: Feb  9 01:25:48 2027 GMT
  host: regard.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Regard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Regard
provider_slug: healthtensor
slug: healthtensor-domain-security
source_filename: healthtensor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:25:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: regard.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthtensor/security/healthtensor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Healthcare
- Clinical Documentation
- Revenue Cycle
---
