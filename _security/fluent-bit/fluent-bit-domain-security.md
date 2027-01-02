---
api_specs:
- filename: fluent-bit-build-api-openapi.yml
  format: yaml
  label: Fluent Bit Build API
  slug: fluent-bit-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-build-api-openapi.yml
- filename: fluent-bit-health-api-openapi.yml
  format: yaml
  label: Fluent Bit Health API
  slug: fluent-bit-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-health-api-openapi.yml
- filename: fluent-bit-metrics-api-openapi.yml
  format: yaml
  label: Fluent Bit Metrics API
  slug: fluent-bit-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-metrics-api-openapi.yml
- filename: fluent-bit-reload-api-openapi.yml
  format: yaml
  label: Fluent Bit Reload API
  slug: fluent-bit-reload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-reload-api-openapi.yml
- filename: fluent-bit-storage-api-openapi.yml
  format: yaml
  label: Fluent Bit Storage API
  slug: fluent-bit-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-storage-api-openapi.yml
- filename: fluent-bit-uptime-api-openapi.yml
  format: yaml
  label: Fluent Bit Uptime API
  slug: fluent-bit-uptime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluent-bit/openapi/fluent-bit-uptime-api-openapi.yml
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
  domain: fluentbit.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 09:57:55 2027 GMT
  host: fluentbit.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 06:29:05 2027 GMT
  host: docs.fluentbit.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fluent Bit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fluent Bit, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fluent Bit
provider_slug: fluent-bit
slug: fluent-bit-domain-security
source_filename: fluent-bit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fluentbit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 09:57:55 2027 GMT\n  hsts: false\n- host: docs.fluentbit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:29:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fluentbit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fluent-bit/security/fluent-bit-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Logging
- Observability
- Metrics
- Open Source
---
