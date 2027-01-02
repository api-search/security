---
api_specs:
- filename: chaldal-accounts-api-openapi.yml
  format: yaml
  label: Chaldal Accounts API
  slug: chaldal-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaldal/openapi/chaldal-accounts-api-openapi.yml
- filename: chaldal-heartbeat-api-openapi.yml
  format: yaml
  label: Chaldal Heartbeat API
  slug: chaldal-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaldal/openapi/chaldal-heartbeat-api-openapi.yml
- filename: chaldal-identity-api-openapi.yml
  format: yaml
  label: Chaldal Identity API
  slug: chaldal-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaldal/openapi/chaldal-identity-api-openapi.yml
- filename: chaldal-organization-api-openapi.yml
  format: yaml
  label: Chaldal Organization API
  slug: chaldal-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaldal/openapi/chaldal-organization-api-openapi.yml
- filename: chaldal-task-api-openapi.yml
  format: yaml
  label: Chaldal Task API
  slug: chaldal-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chaldal/openapi/chaldal-task-api-openapi.yml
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
  domain: chaldal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gogobangla.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 00:27:48 2027 GMT
  host: chaldal.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 28 02:19:32 2027 GMT
  host: gogobangla.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: eggtransport.chaldal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Chaldal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chaldal, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Chaldal
provider_slug: chaldal
slug: chaldal-domain-security
source_filename: chaldal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chaldal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:27:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gogobangla.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:19:32 2027 GMT\n  hsts: false\n- host: eggtransport.chaldal.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: chaldal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gogobangla.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chaldal/security/chaldal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Grocery
- Delivery
- Logistics
- Third Party Logistics
- E-Commerce
- Supply Chain
- Bangladesh
---
