---
api_specs:
- filename: crosstabs-com-aggregate-statistics-api-openapi.yml
  format: yaml
  label: Crosstabs Aggregate statistics API
  slug: crosstabs-com-aggregate-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-aggregate-statistics-api-openapi.yml
- filename: crosstabs-com-chi-square-api-openapi.yml
  format: yaml
  label: Crosstabs Chi Square API
  slug: crosstabs-com-chi-square-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-chi-square-api-openapi.yml
- filename: crosstabs-com-contingency-api-openapi.yml
  format: yaml
  label: Crosstabs Contingency API
  slug: crosstabs-com-contingency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-contingency-api-openapi.yml
- filename: crosstabs-com-fishers-exact-api-openapi.yml
  format: yaml
  label: Crosstabs Fishers Exact API
  slug: crosstabs-com-fishers-exact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-fishers-exact-api-openapi.yml
- filename: crosstabs-com-odds-ratio-api-openapi.yml
  format: yaml
  label: Crosstabs Odds Ratio API
  slug: crosstabs-com-odds-ratio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-odds-ratio-api-openapi.yml
- filename: crosstabs-com-operations-api-openapi.yml
  format: yaml
  label: Crosstabs Operations API
  slug: crosstabs-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crosstabs-com/openapi/crosstabs-com-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crosstabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Mar  1 18:14:16 2027 GMT
  host: crosstabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 30 06:06:29 2026 GMT
  host: www.crosstabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Crosstabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crosstabs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Crosstabs
provider_slug: crosstabs-com
slug: crosstabs-com-domain-security
source_filename: crosstabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crosstabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 18:14:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.crosstabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 06:06:29 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: crosstabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crosstabs-com/security/crosstabs-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Statistics
- Data Analysis
- OpenAPI
- Browser-Based
---
