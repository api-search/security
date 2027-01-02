---
api_specs:
- filename: volcano-jobs-api-openapi.yml
  format: yaml
  label: Volcano Jobs API
  slug: volcano-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volcano/openapi/volcano-jobs-api-openapi.yml
- filename: volcano-podgroups-api-openapi.yml
  format: yaml
  label: Volcano PodGroups API
  slug: volcano-podgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volcano/openapi/volcano-podgroups-api-openapi.yml
- filename: volcano-queues-api-openapi.yml
  format: yaml
  label: Volcano Queues API
  slug: volcano-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volcano/openapi/volcano-queues-api-openapi.yml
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
  domain: volcano.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 03:37:18 2027 GMT
  host: volcano.sh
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
name: Volcano Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volcano, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Volcano
provider_slug: volcano
slug: volcano-domain-security
source_filename: volcano-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volcano.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:37:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: volcano.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volcano/security/volcano-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Batch Processing
- Cloud-Native
- HPC
- Incubating
- Kubernetes
- Scheduling
- Machine Learning
---
