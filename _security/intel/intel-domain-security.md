---
api_specs:
- filename: intel-attestation-api-openapi.yml
  format: yaml
  label: intel Attestation API
  slug: intel-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intel/openapi/intel-attestation-api-openapi.yml
- filename: intel-policies-api-openapi.yml
  format: yaml
  label: intel Policies API
  slug: intel-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intel/openapi/intel-policies-api-openapi.yml
- filename: intel-tokens-api-openapi.yml
  format: yaml
  label: intel Tokens API
  slug: intel-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intel/openapi/intel-tokens-api-openapi.yml
- filename: intel-tools-api-openapi.yml
  format: yaml
  label: intel Tools API
  slug: intel-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intel/openapi/intel-tools-api-openapi.yml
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
  dnssec_validated: false
  domain: intel.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: intel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: docs.trustauthority.intel.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.trustauthority.intel.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Intel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Intel
provider_slug: intel
slug: intel-domain-security
source_filename: intel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\n- host: docs.trustauthority.intel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trustauthority.intel.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: intel.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intel/security/intel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 100
---
