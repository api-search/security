---
api_specs:
- filename: open-fec-candidate-api-openapi.yml
  format: yaml
  label: OpenFEC Candidate API
  slug: open-fec-candidate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-candidate-api-openapi.yml
- filename: open-fec-candidates-api-openapi.yml
  format: yaml
  label: OpenFEC Candidates API
  slug: open-fec-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-candidates-api-openapi.yml
- filename: open-fec-committee-api-openapi.yml
  format: yaml
  label: OpenFEC Committee API
  slug: open-fec-committee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-committee-api-openapi.yml
- filename: open-fec-committees-api-openapi.yml
  format: yaml
  label: OpenFEC Committees API
  slug: open-fec-committees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-committees-api-openapi.yml
- filename: open-fec-elections-api-openapi.yml
  format: yaml
  label: OpenFEC Elections API
  slug: open-fec-elections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-elections-api-openapi.yml
- filename: open-fec-filings-api-openapi.yml
  format: yaml
  label: OpenFEC Filings API
  slug: open-fec-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-filings-api-openapi.yml
- filename: open-fec-names-api-openapi.yml
  format: yaml
  label: OpenFEC Names API
  slug: open-fec-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-names-api-openapi.yml
- filename: open-fec-schedules-api-openapi.yml
  format: yaml
  label: OpenFEC Schedules API
  slug: open-fec-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-fec/openapi/open-fec-schedules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fec.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 14:21:14 2027 GMT
  host: www.fec.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 14:21:24 2027 GMT
  host: api.open.fec.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenFEC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenFEC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: OpenFEC
provider_slug: open-fec
slug: open-fec-domain-security
source_filename: open-fec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fec.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:21:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.open.fec.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:21:24 2027 GMT\n  hsts: null\ndomains:\n- domain: fec.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-fec/security/open-fec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Campaign Finance
- Elections
- FEC
- Federal
- Government
---
