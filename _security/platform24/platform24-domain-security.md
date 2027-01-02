---
api_specs:
- filename: platform24-activities-api-openapi.yml
  format: yaml
  label: Platform24 Activities API
  slug: platform24-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platform24/openapi/platform24-activities-api-openapi.yml
- filename: platform24-data-collect-api-openapi.yml
  format: yaml
  label: Platform24 Data Collect API
  slug: platform24-data-collect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platform24/openapi/platform24-data-collect-api-openapi.yml
- filename: platform24-front-door-connect-api-openapi.yml
  format: yaml
  label: Platform24 Front Door Connect API
  slug: platform24-front-door-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platform24/openapi/platform24-front-door-connect-api-openapi.yml
- filename: platform24-sso-url-api-openapi.yml
  format: yaml
  label: Platform24 Sso Url API
  slug: platform24-sso-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/platform24/openapi/platform24-sso-url-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: platform24.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
hosts:
- cert_expires: Mar  4 11:02:02 2027 GMT
  host: platform24.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 21:26:58 2027 GMT
  host: docs.platform24.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Platform24 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Platform24, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Platform24
provider_slug: platform24
slug: platform24-domain-security
source_filename: platform24-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: platform24.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:02:02 2027 GMT\n  hsts: false\n- host: docs.platform24.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 21:26:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: platform24.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/platform24/security/platform24-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Digital Health
- Platform
- Patient Engagement
- Company
---
