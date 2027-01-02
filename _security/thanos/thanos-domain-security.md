---
api_specs:
- filename: thanos-alerts-api-openapi.yml
  format: yaml
  label: Thanos Alerts API
  slug: thanos-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-alerts-api-openapi.yml
- filename: thanos-blocks-api-openapi.yml
  format: yaml
  label: Thanos Blocks API
  slug: thanos-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-blocks-api-openapi.yml
- filename: thanos-health-api-openapi.yml
  format: yaml
  label: Thanos Health API
  slug: thanos-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-health-api-openapi.yml
- filename: thanos-metadata-api-openapi.yml
  format: yaml
  label: Thanos Metadata API
  slug: thanos-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-metadata-api-openapi.yml
- filename: thanos-metrics-api-openapi.yml
  format: yaml
  label: Thanos Metrics API
  slug: thanos-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-metrics-api-openapi.yml
- filename: thanos-query-api-openapi.yml
  format: yaml
  label: Thanos Query API
  slug: thanos-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-query-api-openapi.yml
- filename: thanos-remote-write-api-openapi.yml
  format: yaml
  label: Thanos Remote Write API
  slug: thanos-remote-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-remote-write-api-openapi.yml
- filename: thanos-rules-api-openapi.yml
  format: yaml
  label: Thanos Rules API
  slug: thanos-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-rules-api-openapi.yml
- filename: thanos-stores-api-openapi.yml
  format: yaml
  label: Thanos Stores API
  slug: thanos-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-stores-api-openapi.yml
- filename: thanos-targets-api-openapi.yml
  format: yaml
  label: Thanos Targets API
  slug: thanos-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thanos/openapi/thanos-targets-api-openapi.yml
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
  domain: thanos.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 13 21:59:36 2027 GMT
  host: thanos.io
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
name: Thanos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Thanos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Thanos
provider_slug: thanos
slug: thanos-domain-security
source_filename: thanos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thanos.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:59:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thanos.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thanos/security/thanos-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Metrics
- Monitoring
- Observability
- Prometheus
- Time Series Database
---
