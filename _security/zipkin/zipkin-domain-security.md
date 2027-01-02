---
api_specs:
- filename: zipkin-autocomplete-api-openapi.yml
  format: yaml
  label: Zipkin Autocomplete API
  slug: zipkin-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-autocomplete-api-openapi.yml
- filename: zipkin-dependencies-api-openapi.yml
  format: yaml
  label: Zipkin Dependencies API
  slug: zipkin-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-dependencies-api-openapi.yml
- filename: zipkin-health-api-openapi.yml
  format: yaml
  label: Zipkin Health API
  slug: zipkin-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-health-api-openapi.yml
- filename: zipkin-services-api-openapi.yml
  format: yaml
  label: Zipkin Services API
  slug: zipkin-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-services-api-openapi.yml
- filename: zipkin-spans-api-openapi.yml
  format: yaml
  label: Zipkin Spans API
  slug: zipkin-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-spans-api-openapi.yml
- filename: zipkin-traces-api-openapi.yml
  format: yaml
  label: Zipkin Traces API
  slug: zipkin-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zipkin/openapi/zipkin-traces-api-openapi.yml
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
  domain: zipkin.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 28 09:44:16 2027 GMT
  host: zipkin.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zipkin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zipkin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Zipkin
provider_slug: zipkin
slug: zipkin-domain-security
source_filename: zipkin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zipkin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:44:16 2027 GMT\n  hsts: false\ndomains:\n- domain: zipkin.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zipkin/security/zipkin-domain-security.yml
summary_line: TLSv1.3
tags:
- Distributed Tracing
- Observability
- Open Source
- Microservices
---
