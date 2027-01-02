---
api_specs:
- filename: pepperdata-alarms-api-openapi.yml
  format: yaml
  label: Pepperdata Alarms API
  slug: pepperdata-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepperdata/openapi/pepperdata-alarms-api-openapi.yml
- filename: pepperdata-job-details-api-openapi.yml
  format: yaml
  label: Pepperdata Job Details API
  slug: pepperdata-job-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepperdata/openapi/pepperdata-job-details-api-openapi.yml
- filename: pepperdata-metrics-api-openapi.yml
  format: yaml
  label: Pepperdata Metrics API
  slug: pepperdata-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepperdata/openapi/pepperdata-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pepperdata.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- host: www.pepperdata.com
  https: false
  https_record:
    present: false
- cert_expires: Feb 11 23:59:59 2027 GMT
  host: docs.pepperdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 29 00:23:12 2027 GMT
  host: dashboard.pepperdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pepperdata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pepperdata, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pepperdata
provider_slug: pepperdata
slug: pepperdata-domain-security
source_filename: pepperdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pepperdata.com\n  https_record:\n    present: false\n  https: false\n- host: docs.pepperdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dashboard.pepperdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:23:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pepperdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pepperdata/security/pepperdata-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Observability
- Monitoring
- Kubernetes
- Big Data
- Cost Optimization
- Metrics
- APM
---
