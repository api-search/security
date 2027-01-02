---
api_specs:
- filename: regfish-com-openapi-generated.yml
  format: yaml
  label: regfish API
  slug: regfish-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regfish-com/openapi/_ae-authored/regfish-com-openapi-generated.yml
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
  domain: regfish.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 06:04:17 2027 GMT
  host: regfish.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:53:35 2027 GMT
  host: docs.regfish.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:45:45 2027 GMT
  host: api.regfish.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: regfish Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for regfish, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: regfish
provider_slug: regfish-com
slug: regfish-com-domain-security
source_filename: regfish-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: regfish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:04:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.regfish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:53:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.regfish.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:45:45 2027 GMT\n  hsts: null\ndomains:\n- domain: regfish.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regfish-com/security/regfish-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Domains
- Email Hosting
- Web Hosting
- DNS
- Managed WordPress
- Agency Plans
---
