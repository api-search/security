---
api_specs:
- filename: nus-authorization-api-openapi.yml
  format: yaml
  label: National University of Singapore Authorization API
  slug: nus-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-authorization-api-openapi.yml
- filename: nus-discovery-api-openapi.yml
  format: yaml
  label: National University of Singapore Discovery API
  slug: nus-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-discovery-api-openapi.yml
- filename: nus-session-api-openapi.yml
  format: yaml
  label: National University of Singapore Session API
  slug: nus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-session-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nus.edu.sg
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Dec 27 02:42:49 2026 GMT
  host: nus.edu.sg
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 27 02:42:49 2026 GMT
  host: nusit.nus.edu.sg
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: nnextbus.nus.edu.sg
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: National University of Singapore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National University of Singapore, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: National University of Singapore
provider_slug: nus
slug: nus-domain-security
source_filename: nus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nus.edu.sg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 02:42:49 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: nusit.nus.edu.sg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 02:42:49 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: nnextbus.nus.edu.sg\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: nus.edu.sg\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nus/security/nus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Singapore
- Research
- Identity Federation
- Research Repository
- Course Catalog
- Open Access
- LMS
---
