---
api_specs:
- filename: fcsapi-forex-api-openapi.yml
  format: yaml
  label: FCS API Forex API
  slug: fcsapi-forex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-forex-api-openapi.yml
- filename: fcsapi-raw-api-openapi.yml
  format: yaml
  label: FCS API Raw API
  slug: fcsapi-raw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-raw-api-openapi.yml
- filename: fcsapi-stock-api-openapi.yml
  format: yaml
  label: FCS API Stock API
  slug: fcsapi-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fcsapi/openapi/fcsapi-stock-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fcsapi.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 07:08:44 2027 GMT
  host: fcsapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.fcsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
- cert_expires: Jan 30 06:02:34 2027 GMT
  host: api-v4.fcsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FCS API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FCS API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FCS API
provider_slug: fcsapi
slug: fcsapi-domain-security
source_filename: fcsapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fcsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:08:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fcsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\n- host: api-v4.fcsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:02:34 2027 GMT\n  hsts: null\ndomains:\n- domain: fcsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fcsapi/security/fcsapi-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Foreign Exchange
- Cryptocurrency
- Stocks
- Data API
---
