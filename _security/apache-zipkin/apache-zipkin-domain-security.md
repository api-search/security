---
api_specs:
- filename: apache-zipkin-autocomplete-api-openapi.yml
  format: yaml
  label: Apache Zipkin Autocomplete API
  slug: apache-zipkin-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-zipkin/openapi/apache-zipkin-autocomplete-api-openapi.yml
- filename: apache-zipkin-services-api-openapi.yml
  format: yaml
  label: Apache Zipkin Services API
  slug: apache-zipkin-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-zipkin/openapi/apache-zipkin-services-api-openapi.yml
- filename: apache-zipkin-spans-api-openapi.yml
  format: yaml
  label: Apache Zipkin Spans API
  slug: apache-zipkin-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-zipkin/openapi/apache-zipkin-spans-api-openapi.yml
- filename: apache-zipkin-traces-api-openapi.yml
  format: yaml
  label: Apache Zipkin Traces API
  slug: apache-zipkin-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-zipkin/openapi/apache-zipkin-traces-api-openapi.yml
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
name: Apache Zipkin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Zipkin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Apache Zipkin
provider_slug: apache-zipkin
slug: apache-zipkin-domain-security
source_filename: apache-zipkin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zipkin.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:44:16 2027 GMT\n  hsts: false\ndomains:\n- domain: zipkin.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-zipkin/security/apache-zipkin-domain-security.yml
summary_line: TLSv1.3
tags:
- Distributed Tracing
- Microservices
- Monitoring
- Observability
- Open Source
---
