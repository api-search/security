---
api_specs:
- filename: humana-clinical-api-openapi.yml
  format: yaml
  label: Humana Clinical API
  slug: humana-clinical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humana/openapi/humana-clinical-api-openapi.yml
- filename: humana-coverage-api-openapi.yml
  format: yaml
  label: Humana Coverage API
  slug: humana-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humana/openapi/humana-coverage-api-openapi.yml
- filename: humana-demographic-api-openapi.yml
  format: yaml
  label: Humana Demographic API
  slug: humana-demographic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humana/openapi/humana-demographic-api-openapi.yml
- filename: humana-medications-api-openapi.yml
  format: yaml
  label: Humana Medications API
  slug: humana-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humana/openapi/humana-medications-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: humana.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - dropbox
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: developers.humana.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.humana.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: fhir.humana.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Humana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Humana, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Humana
provider_slug: humana
slug: humana-domain-security
source_filename: humana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.humana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.humana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fhir.humana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: humana.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/humana/security/humana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- FHIR
- Health Insurance
- Healthcare
- Interoperability
- Medicare
- Fortune 100
---
