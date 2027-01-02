---
api_specs:
- filename: evident-id-results-api-openapi.yml
  format: yaml
  label: Evident Results API
  slug: evident-id-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evident-id/openapi/evident-id-results-api-openapi.yml
- filename: evident-id-submission-api-openapi.yml
  format: yaml
  label: Evident Submission API
  slug: evident-id-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evident-id/openapi/evident-id-submission-api-openapi.yml
- filename: evident-id-verification-requests-api-openapi.yml
  format: yaml
  label: Evident Verification Requests API
  slug: evident-id-verification-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evident-id/openapi/evident-id-verification-requests-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: evidentid.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jan 18 13:04:30 2027 GMT
  host: www.evidentid.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 19:28:15 2027 GMT
  host: verify.api.evidentid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:13:12 2027 GMT
  host: verify.api.demo.evidentid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Evident Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evident, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Evident
provider_slug: evident-id
slug: evident-id-domain-security
source_filename: evident-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.evidentid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 13:04:30 2027 GMT\n  hsts: false\n- host: verify.api.evidentid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:28:15 2027 GMT\n  hsts: null\n- host: verify.api.demo.evidentid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 15:13:12 2027 GMT\n  hsts: null\ndomains:\n- domain: evidentid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evident-id/security/evident-id-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity Verification
- Credential Verification
- Background Checks
- Insurance Verification
- COI
---
