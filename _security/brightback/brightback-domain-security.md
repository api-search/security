---
api_specs:
- filename: brightback-retention-api-openapi.yml
  format: yaml
  label: brightback Retention API
  slug: brightback-retention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brightback/openapi/brightback-retention-api-openapi.yml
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
  domain: brightback.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: brightback.com
  https: false
  https_record:
    present: false
- host: help.brightback.com
  https: false
  https_record:
    present: false
- cert_expires: Jul  3 00:01:29 2027 GMT
  host: app.brightback.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: brightback Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for brightback, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: brightback
provider_slug: brightback
slug: brightback-domain-security
source_filename: brightback-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brightback.com\n  https_record:\n    present: false\n  https: false\n- host: help.brightback.com\n  https_record:\n    present: false\n  https: false\n- host: app.brightback.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  3 00:01:29 2027 GMT\n  hsts: null\ndomains:\n- domain: brightback.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brightback/security/brightback-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Churn Prevention
- Customer Retention
- Subscription
- Cancellation
- Software-as-a-Service
---
