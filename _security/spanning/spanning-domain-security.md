---
api_specs:
- filename: spanning-exports-api-openapi.yml
  format: yaml
  label: Spanning Exports API
  slug: spanning-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spanning/openapi/spanning-exports-api-openapi.yml
- filename: spanning-shared-drives-api-openapi.yml
  format: yaml
  label: Spanning Shared Drives API
  slug: spanning-shared-drives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spanning/openapi/spanning-shared-drives-api-openapi.yml
- filename: spanning-users-api-openapi.yml
  format: yaml
  label: Spanning Users API
  slug: spanning-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spanning/openapi/spanning-users-api-openapi.yml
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
  domain: spanning.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spanningbackup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: spanning.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: o365-us.spanningbackup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.spanningbackup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spanning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spanning, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spanning
provider_slug: spanning
slug: spanning-domain-security
source_filename: spanning-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spanning.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: o365-us.spanningbackup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spanningbackup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spanning.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n- domain: spanningbackup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spanning/security/spanning-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Protection
- SaaS Backup
- Cloud Backup
- Microsoft 365
- Google Workspace
- Salesforce
---
