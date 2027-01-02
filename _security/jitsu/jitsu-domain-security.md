---
api_specs:
- filename: jitsu-batch-api-openapi.yml
  format: yaml
  label: Jitsu Batch API
  slug: jitsu-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitsu/openapi/jitsu-batch-api-openapi.yml
- filename: jitsu-ingestion-api-openapi.yml
  format: yaml
  label: Jitsu Ingestion API
  slug: jitsu-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jitsu/openapi/jitsu-ingestion-api-openapi.yml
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
  domain: jitsu.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 17:17:31 2027 GMT
  host: jitsu.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 08:38:18 2027 GMT
  host: use.jitsu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jitsu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jitsu, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jitsu
provider_slug: jitsu
slug: jitsu-domain-security
source_filename: jitsu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jitsu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:17:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: use.jitsu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:38:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jitsu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jitsu/security/jitsu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event Data
- CDP
- Data Pipeline
- Analytics
- Open Source
- Ingestion
- Customer Data Platform
---
