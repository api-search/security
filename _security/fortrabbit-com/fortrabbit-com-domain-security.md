---
api_specs:
- filename: fortrabbit-com-api-openapi.json
  format: json
  label: fortrabbit API API
  slug: fortrabbit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortrabbit-com/openapi/_original/fortrabbit-com-api-openapi.json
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
  domain: fortrabbit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - stripe
hosts:
- cert_expires: Mar 13 11:06:13 2027 GMT
  host: fortrabbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:20:36 2027 GMT
  host: docs.fortrabbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 02:20:36 2027 GMT
  host: api.fortrabbit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: fortrabbit-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for fortrabbit-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: fortrabbit-com
provider_slug: fortrabbit-com
slug: fortrabbit-com-domain-security
source_filename: fortrabbit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fortrabbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 11:06:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.fortrabbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:20:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fortrabbit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:20:36 2027 GMT\n  hsts: false\ndomains:\n- domain: fortrabbit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortrabbit-com/security/fortrabbit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PHP hosting
- Managed Cloud
- Web Hosting
- Agency solutions
- Startup hosting
- Developer Platform
---
