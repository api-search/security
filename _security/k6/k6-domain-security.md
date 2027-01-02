---
api_specs:
- filename: k6-load-tests-api-openapi.yml
  format: yaml
  label: K6 Load tests API
  slug: k6-load-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k6/openapi/k6-load-tests-api-openapi.yml
- filename: k6-load-zones-api-openapi.yml
  format: yaml
  label: K6 Load zones API
  slug: k6-load-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k6/openapi/k6-load-zones-api-openapi.yml
- filename: k6-projects-api-openapi.yml
  format: yaml
  label: K6 Projects API
  slug: k6-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k6/openapi/k6-projects-api-openapi.yml
- filename: k6-schedules-api-openapi.yml
  format: yaml
  label: K6 Schedules API
  slug: k6-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k6/openapi/k6-schedules-api-openapi.yml
- filename: k6-test-runs-api-openapi.yml
  format: yaml
  label: K6 Test runs API
  slug: k6-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/k6/openapi/k6-test-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  domain: k6.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: k6.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: api.k6.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: K6 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for K6, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: K6
provider_slug: k6
slug: k6-domain-security
source_filename: k6-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: k6.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: false\n- host: api.k6.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: k6.io\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/k6/security/k6-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Load Testing
- Testing
- Performance
- API Testing
- Open Source
---
