---
api_specs:
- filename: cbgc-io-account-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Account API
  slug: cbgc-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-account-api-openapi.yml
- filename: cbgc-io-checks-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Checks API
  slug: cbgc-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-checks-api-openapi.yml
- filename: cbgc-io-clients-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Clients API
  slug: cbgc-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-clients-api-openapi.yml
- filename: cbgc-io-connect-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Connect API
  slug: cbgc-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-connect-api-openapi.yml
- filename: cbgc-io-products-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Products API
  slug: cbgc-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-products-api-openapi.yml
- filename: cbgc-io-settings-api-openapi.yml
  format: yaml
  label: Christian Background Checks Partner API Settings API
  slug: cbgc-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cbgc-io/openapi/cbgc-io-settings-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: christianbackgroundchecks.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cbgc.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 31 08:38:59 2027 GMT
  host: christianbackgroundchecks.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 12 23:59:59 2027 GMT
  host: partners.cbgc.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Christian Background Checks Partner API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Christian Background Checks Partner API, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Christian Background Checks Partner API
provider_slug: cbgc-io
slug: cbgc-io-domain-security
source_filename: cbgc-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: christianbackgroundchecks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 08:38:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partners.cbgc.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: christianbackgroundchecks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n- domain: cbgc.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cbgc-io/security/cbgc-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Background Checks
- Screening
- Churches
- Ministry
- Volunteer Management
- Compliance
- Webhooks
- MCP
---
