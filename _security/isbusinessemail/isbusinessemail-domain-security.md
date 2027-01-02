---
api_specs:
- filename: isbusinessemail-check-api-openapi.yml
  format: yaml
  label: isBusinessEmail Check API
  slug: isbusinessemail-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-check-api-openapi.yml
- filename: isbusinessemail-feedback-api-openapi.yml
  format: yaml
  label: isBusinessEmail Feedback API
  slug: isbusinessemail-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-feedback-api-openapi.yml
- filename: isbusinessemail-health-api-openapi.yml
  format: yaml
  label: isBusinessEmail Health API
  slug: isbusinessemail-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-health-api-openapi.yml
- filename: isbusinessemail-usage-api-openapi.yml
  format: yaml
  label: isBusinessEmail Usage API
  slug: isbusinessemail-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbusinessemail/openapi/isbusinessemail-usage-api-openapi.yml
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
  domain: isbusinessemail.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 12:04:40 2027 GMT
  host: isbusinessemail.com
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
- cert_expires: Mar  2 12:04:40 2027 GMT
  host: api.isbusinessemail.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: isBusinessEmail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for isBusinessEmail, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: isBusinessEmail
provider_slug: isbusinessemail
slug: isbusinessemail-domain-security
source_filename: isbusinessemail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isbusinessemail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:04:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.isbusinessemail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:04:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: isbusinessemail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isbusinessemail/security/isbusinessemail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email Verification
- Business Tools
- EU-hosted
---
