---
api_specs:
- filename: validemail-net-account-api-openapi.yml
  format: yaml
  label: ValidEmail Account API
  slug: validemail-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validemail-net/openapi/validemail-net-account-api-openapi.yml
- filename: validemail-net-verification-api-openapi.yml
  format: yaml
  label: ValidEmail Verification API
  slug: validemail-net-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validemail-net/openapi/validemail-net-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: validemail.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:45:41 2027 GMT
  host: validemail.net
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ValidEmail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ValidEmail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ValidEmail
provider_slug: validemail-net
slug: validemail-net-domain-security
source_filename: validemail-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: validemail.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:45:41 2027 GMT\n  hsts: null\ndomains:\n- domain: validemail.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/validemail-net/security/validemail-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Verification
- API
- Bulk Processing
- Real-time
- Data Hygiene
- Company
---
