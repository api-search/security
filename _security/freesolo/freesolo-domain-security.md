---
api_specs:
- filename: freesolo-auth-api-openapi.yml
  format: yaml
  label: Freesolo Auth API
  slug: freesolo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-auth-api-openapi.yml
- filename: freesolo-billing-api-openapi.yml
  format: yaml
  label: Freesolo Billing API
  slug: freesolo-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-billing-api-openapi.yml
- filename: freesolo-evals-api-openapi.yml
  format: yaml
  label: Freesolo Evals API
  slug: freesolo-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-evals-api-openapi.yml
- filename: freesolo-flash-api-openapi.yml
  format: yaml
  label: Freesolo Flash API
  slug: freesolo-flash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-flash-api-openapi.yml
- filename: freesolo-projects-api-openapi.yml
  format: yaml
  label: Freesolo Projects API
  slug: freesolo-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-projects-api-openapi.yml
- filename: freesolo-recording-proxy-api-openapi.yml
  format: yaml
  label: Freesolo Recording Proxy API
  slug: freesolo-recording-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-recording-proxy-api-openapi.yml
- filename: freesolo-runs-api-openapi.yml
  format: yaml
  label: Freesolo Runs API
  slug: freesolo-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-runs-api-openapi.yml
- filename: freesolo-runs-internal-api-openapi.yml
  format: yaml
  label: Freesolo Runs Internal API
  slug: freesolo-runs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-runs-internal-api-openapi.yml
- filename: freesolo-serving-api-openapi.yml
  format: yaml
  label: Freesolo Serving API
  slug: freesolo-serving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-serving-api-openapi.yml
- filename: freesolo-system-api-openapi.yml
  format: yaml
  label: Freesolo System API
  slug: freesolo-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-system-api-openapi.yml
- filename: freesolo-trace-scores-api-openapi.yml
  format: yaml
  label: Freesolo Trace Scores API
  slug: freesolo-trace-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-trace-scores-api-openapi.yml
- filename: freesolo-traces-api-openapi.yml
  format: yaml
  label: Freesolo Traces API
  slug: freesolo-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-traces-api-openapi.yml
- filename: freesolo-training-api-openapi.yml
  format: yaml
  label: Freesolo Training API
  slug: freesolo-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-training-api-openapi.yml
- filename: freesolo-training-internal-api-openapi.yml
  format: yaml
  label: Freesolo Training Internal API
  slug: freesolo-training-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freesolo/openapi/freesolo-training-internal-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freesolo.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 23:53:09 2027 GMT
  host: freesolo.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 15 00:05:42 2027 GMT
  host: docs.freesolo.co
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  5 08:08:52 2027 GMT
  host: api.freesolo.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freesolo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freesolo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Freesolo
provider_slug: freesolo
slug: freesolo-domain-security
source_filename: freesolo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freesolo.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.freesolo.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:05:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.freesolo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 08:08:52 2027 GMT\n  hsts: null\ndomains:\n- domain: freesolo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freesolo/security/freesolo-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Machine Learning
- Platform
- Training
- Artificial Intelligence
---
