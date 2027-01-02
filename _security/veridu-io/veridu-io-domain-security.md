---
api_specs:
- filename: veridu-io-account-api-openapi.yml
  format: yaml
  label: Veridu Account API
  slug: veridu-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-account-api-openapi.yml
- filename: veridu-io-auth-api-openapi.yml
  format: yaml
  label: Veridu Auth API
  slug: veridu-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-auth-api-openapi.yml
- filename: veridu-io-health-api-openapi.yml
  format: yaml
  label: Veridu Health API
  slug: veridu-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-health-api-openapi.yml
- filename: veridu-io-reviews-api-openapi.yml
  format: yaml
  label: Veridu Reviews API
  slug: veridu-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-reviews-api-openapi.yml
- filename: veridu-io-status-api-openapi.yml
  format: yaml
  label: Veridu Status API
  slug: veridu-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridu-io/openapi/veridu-io-status-api-openapi.yml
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
  domain: veridu.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 26 15:12:05 2027 GMT
  host: veridu.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 03:17:26 2027 GMT
  host: api.veridu.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Veridu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veridu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Veridu
provider_slug: veridu-io
slug: veridu-io-domain-security
source_filename: veridu-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veridu.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 15:12:05 2027 GMT\n  hsts: false\n- host: api.veridu.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 03:17:26 2027 GMT\n  hsts: null\ndomains:\n- domain: veridu.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veridu-io/security/veridu-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Code Review
- Automation
- Developer Tools
- Open Source
---
