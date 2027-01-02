---
api_specs:
- filename: chamber-capacity-api-openapi.yml
  format: yaml
  label: Chamber Capacity API
  slug: chamber-capacity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chamber/openapi/chamber-capacity-api-openapi.yml
- filename: chamber-health-api-openapi.yml
  format: yaml
  label: Chamber Health API
  slug: chamber-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chamber/openapi/chamber-health-api-openapi.yml
- filename: chamber-metrics-api-openapi.yml
  format: yaml
  label: Chamber Metrics API
  slug: chamber-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chamber/openapi/chamber-metrics-api-openapi.yml
- filename: chamber-workloads-api-openapi.yml
  format: yaml
  label: Chamber Workloads API
  slug: chamber-workloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chamber/openapi/chamber-workloads-api-openapi.yml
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
  domain: usechamber.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 11:28:25 2027 GMT
  host: www.usechamber.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 18:05:55 2027 GMT
  host: docs.usechamber.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: api.usechamber.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chamber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chamber, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Chamber
provider_slug: chamber
slug: chamber-domain-security
source_filename: chamber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usechamber.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 11:28:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.usechamber.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 18:05:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usechamber.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: usechamber.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chamber/security/chamber-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- GPU
- AIOps
- Machine Learning
- MLOps
- Infrastructure
- Cloud
- Kubernetes
- Observability
- Monitoring
- Company
---
