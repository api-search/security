---
api_specs:
- filename: ffraud-com-account-api-openapi.yml
  format: yaml
  label: FFraud Account API
  slug: ffraud-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-account-api-openapi.yml
- filename: ffraud-com-community-api-openapi.yml
  format: yaml
  label: FFraud Community API
  slug: ffraud-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-community-api-openapi.yml
- filename: ffraud-com-compatibility-api-openapi.yml
  format: yaml
  label: FFraud Compatibility API
  slug: ffraud-com-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-compatibility-api-openapi.yml
- filename: ffraud-com-device-api-openapi.yml
  format: yaml
  label: FFraud Device API
  slug: ffraud-com-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-device-api-openapi.yml
- filename: ffraud-com-domain-api-openapi.yml
  format: yaml
  label: FFraud Domain API
  slug: ffraud-com-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-domain-api-openapi.yml
- filename: ffraud-com-email-api-openapi.yml
  format: yaml
  label: FFraud Email API
  slug: ffraud-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-email-api-openapi.yml
- filename: ffraud-com-ip-api-openapi.yml
  format: yaml
  label: FFraud IP API
  slug: ffraud-com-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-ip-api-openapi.yml
- filename: ffraud-com-system-api-openapi.yml
  format: yaml
  label: FFraud System API
  slug: ffraud-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ffraud-com/openapi/ffraud-com-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ffraud.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 19:32:40 2027 GMT
  host: ffraud.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:32:40 2027 GMT
  host: api.ffraud.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FFraud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FFraud, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FFraud
provider_slug: ffraud-com
slug: ffraud-com-domain-security
source_filename: ffraud-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ffraud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:32:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ffraud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:32:40 2027 GMT\n  hsts: null\ndomains:\n- domain: ffraud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ffraud-com/security/ffraud-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fraud Prevention
- IP Lookup
- Email Verification
- Device Fingerprinting
- Open Data
---
