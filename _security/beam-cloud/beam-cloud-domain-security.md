---
api_specs:
- filename: beam-cloud-task-queues-api-openapi.yml
  format: yaml
  label: Beam Task Queues API
  slug: beam-cloud-task-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-cloud/openapi/beam-cloud-task-queues-api-openapi.yml
- filename: beam-cloud-tasks-api-openapi.yml
  format: yaml
  label: Beam Tasks API
  slug: beam-cloud-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-cloud/openapi/beam-cloud-tasks-api-openapi.yml
- filename: beam-cloud-web-endpoints-api-openapi.yml
  format: yaml
  label: Beam Web Endpoints API
  slug: beam-cloud-web-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beam-cloud/openapi/beam-cloud-web-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beam.cloud
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Feb 28 02:28:39 2027 GMT
  host: www.beam.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 09:07:10 2027 GMT
  host: docs.beam.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 14 12:59:08 2027 GMT
  host: app.beam.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Beam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beam, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Beam
provider_slug: beam-cloud
slug: beam-cloud-domain-security
source_filename: beam-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.beam.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:28:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.beam.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:07:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.beam.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 14 12:59:08 2027 GMT\n  hsts: null\ndomains:\n- domain: beam.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beam-cloud/security/beam-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Serverless
- GPU
- Python
- Inference
- Containers
- Real-Time
---
