---
api_specs:
- filename: revampverify-io-remake-api-openapi.yml
  format: yaml
  label: RevampVerify.io Remake API
  slug: revampverify-io-remake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-remake-api-openapi.yml
- filename: revampverify-io-scan-api-openapi.yml
  format: yaml
  label: RevampVerify.io Scan API
  slug: revampverify-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-scan-api-openapi.yml
- filename: revampverify-io-verify-api-openapi.yml
  format: yaml
  label: RevampVerify.io Verify API
  slug: revampverify-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-verify-api-openapi.yml
- filename: revampverify-io-x402-api-openapi.yml
  format: yaml
  label: RevampVerify.io X402 API
  slug: revampverify-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revampverify-io/openapi/revampverify-io-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: revampverify.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 13:09:13 2027 GMT
  host: revampverify.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RevampVerify.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RevampVerify.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RevampVerify.io
provider_slug: revampverify-io
slug: revampverify-io-domain-security
source_filename: revampverify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: revampverify.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:09:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: revampverify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revampverify-io/security/revampverify-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- WebApp
- Verification
- Compliance
---
