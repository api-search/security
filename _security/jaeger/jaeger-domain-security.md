---
api_specs:
- filename: jaeger-dependencies-api-openapi.yml
  format: yaml
  label: Jaeger Dependencies API
  slug: jaeger-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaeger/openapi/jaeger-dependencies-api-openapi.yml
- filename: jaeger-metrics-api-openapi.yml
  format: yaml
  label: Jaeger Metrics API
  slug: jaeger-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaeger/openapi/jaeger-metrics-api-openapi.yml
- filename: jaeger-services-api-openapi.yml
  format: yaml
  label: Jaeger Services API
  slug: jaeger-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaeger/openapi/jaeger-services-api-openapi.yml
- filename: jaeger-traces-api-openapi.yml
  format: yaml
  label: Jaeger Traces API
  slug: jaeger-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaeger/openapi/jaeger-traces-api-openapi.yml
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
  domain: jaegertracing.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 05:09:02 2027 GMT
  host: www.jaegertracing.io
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
name: Jaeger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jaeger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Jaeger
provider_slug: jaeger
slug: jaeger-domain-security
source_filename: jaeger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jaegertracing.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:09:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jaegertracing.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jaeger/security/jaeger-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Distributed Tracing
- Microservices
- Monitoring
- Observability
---
