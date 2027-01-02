---
api_specs:
- filename: pyloapp-com-openapi-generated.yml
  format: yaml
  label: pylo API
  slug: pyloapp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pyloapp-com/openapi/_ae-authored/pyloapp-com-openapi-generated.yml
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
  domain: pyloapp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 12:37:28 2027 GMT
  host: pyloapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 21:08:39 2027 GMT
  host: docs.pyloapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 22:03:44 2027 GMT
  host: api.pyloapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: pylo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pylo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pylo
provider_slug: pyloapp-com
slug: pyloapp-com-domain-security
source_filename: pyloapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pyloapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:37:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pyloapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:08:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pyloapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 22:03:44 2027 GMT\n  hsts: null\ndomains:\n- domain: pyloapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pyloapp-com/security/pyloapp-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- BaaS
- Backend
- Platform
- Developers
---
