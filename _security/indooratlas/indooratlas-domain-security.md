---
api_specs:
- filename: indooratlas-openapi-generated.yml
  format: yaml
  label: IndoorAtlas API
  slug: indooratlas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/indooratlas/openapi/_ae-authored/indooratlas-openapi-generated.yml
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
  domain: indooratlas.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 07:33:34 2027 GMT
  host: www.indooratlas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 13:53:43 2027 GMT
  host: docs.indooratlas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: positioning-api.indooratlas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: IndoorAtlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IndoorAtlas, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: IndoorAtlas
provider_slug: indooratlas
slug: indooratlas-domain-security
source_filename: indooratlas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.indooratlas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:33:34 2027 GMT\n  hsts: false\n- host: docs.indooratlas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:53:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: positioning-api.indooratlas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: indooratlas.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/indooratlas/security/indooratlas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Indoor
- Positioning
- SDK
- Mapping
- IoT
---
