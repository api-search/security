---
api_specs:
- filename: fvapgov-ballot-rules-api-openapi.yml
  format: yaml
  label: FVAP.gov Ballot Rules API
  slug: fvapgov-ballot-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-ballot-rules-api-openapi.yml
- filename: fvapgov-deadline-dates-api-openapi.yml
  format: yaml
  label: FVAP.gov Deadline Dates API
  slug: fvapgov-deadline-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-deadline-dates-api-openapi.yml
- filename: fvapgov-election-offices-api-openapi.yml
  format: yaml
  label: FVAP.gov Election Offices API
  slug: fvapgov-election-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-election-offices-api-openapi.yml
- filename: fvapgov-evag-api-openapi.yml
  format: yaml
  label: FVAP.gov eVAG API
  slug: fvapgov-evag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-evag-api-openapi.yml
- filename: fvapgov-important-info-api-openapi.yml
  format: yaml
  label: FVAP.gov Important Info API
  slug: fvapgov-important-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-important-info-api-openapi.yml
- filename: fvapgov-schema-api-openapi.yml
  format: yaml
  label: FVAP.gov Schema API
  slug: fvapgov-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fvapgov/openapi/fvapgov-schema-api-openapi.yml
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
  domain: fvap.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 15:46:19 2027 GMT
  host: www.fvap.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FVAP.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FVAP.gov, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FVAP.gov
provider_slug: fvapgov
slug: fvapgov-domain-security
source_filename: fvapgov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fvap.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 10 15:46:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fvap.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fvapgov/security/fvapgov-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Government
- Voting
---
