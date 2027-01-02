---
api_specs:
- filename: micronaut-beans-api-openapi.yml
  format: yaml
  label: Micronaut Beans API
  slug: micronaut-beans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-beans-api-openapi.yml
- filename: micronaut-configuration-api-openapi.yml
  format: yaml
  label: Micronaut Configuration API
  slug: micronaut-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-configuration-api-openapi.yml
- filename: micronaut-environment-api-openapi.yml
  format: yaml
  label: Micronaut Environment API
  slug: micronaut-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-environment-api-openapi.yml
- filename: micronaut-health-api-openapi.yml
  format: yaml
  label: Micronaut Health API
  slug: micronaut-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-health-api-openapi.yml
- filename: micronaut-info-api-openapi.yml
  format: yaml
  label: Micronaut Info API
  slug: micronaut-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-info-api-openapi.yml
- filename: micronaut-jvm-api-openapi.yml
  format: yaml
  label: Micronaut JVM API
  slug: micronaut-jvm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-jvm-api-openapi.yml
- filename: micronaut-lifecycle-api-openapi.yml
  format: yaml
  label: Micronaut Lifecycle API
  slug: micronaut-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-lifecycle-api-openapi.yml
- filename: micronaut-loggers-api-openapi.yml
  format: yaml
  label: Micronaut Loggers API
  slug: micronaut-loggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-loggers-api-openapi.yml
- filename: micronaut-metrics-api-openapi.yml
  format: yaml
  label: Micronaut Metrics API
  slug: micronaut-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-metrics-api-openapi.yml
- filename: micronaut-routes-api-openapi.yml
  format: yaml
  label: Micronaut Routes API
  slug: micronaut-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micronaut/openapi/micronaut-routes-api-openapi.yml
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
  domain: micronaut.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 02:48:20 2027 GMT
  host: micronaut.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Micronaut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Micronaut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Micronaut
provider_slug: micronaut
slug: micronaut-domain-security
source_filename: micronaut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: micronaut.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:48:20 2027 GMT\n  hsts: false\ndomains:\n- domain: micronaut.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/micronaut/security/micronaut-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cloud-Native
- Framework
- Java
- JVM
- Microservices
- Serverless
---
