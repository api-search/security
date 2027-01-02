---
api_specs:
- filename: machinesignal-it-health-api-openapi.yml
  format: yaml
  label: machinesignal-it Health API
  slug: machinesignal-it-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinesignal-it/openapi/machinesignal-it-health-api-openapi.yml
- filename: machinesignal-it-lead-opportunity-score-api-openapi.yml
  format: yaml
  label: machinesignal-it Lead Opportunity Score API
  slug: machinesignal-it-lead-opportunity-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinesignal-it/openapi/machinesignal-it-lead-opportunity-score-api-openapi.yml
- filename: machinesignal-it-order-intents-api-openapi.yml
  format: yaml
  label: machinesignal-it Order Intents API
  slug: machinesignal-it-order-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinesignal-it/openapi/machinesignal-it-order-intents-api-openapi.yml
- filename: machinesignal-it-previews-api-openapi.yml
  format: yaml
  label: machinesignal-it Previews API
  slug: machinesignal-it-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinesignal-it/openapi/machinesignal-it-previews-api-openapi.yml
- filename: machinesignal-it-usage-api-openapi.yml
  format: yaml
  label: machinesignal-it Usage API
  slug: machinesignal-it-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinesignal-it/openapi/machinesignal-it-usage-api-openapi.yml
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
  domain: machinesignal.it
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 02:41:20 2027 GMT
  host: machinesignal.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 07:54:21 2027 GMT
  host: staging.machinesignal.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:44:20 2027 GMT
  host: api.machinesignal.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: machinesignal-it Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for machinesignal-it, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: machinesignal-it
provider_slug: machinesignal-it
slug: machinesignal-it-domain-security
source_filename: machinesignal-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: machinesignal.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 02:41:20 2027 GMT\n  hsts: false\n- host: staging.machinesignal.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:54:21 2027 GMT\n  hsts: null\n- host: api.machinesignal.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:44:20 2027 GMT\n  hsts: null\ndomains:\n- domain: machinesignal.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/machinesignal-it/security/machinesignal-it-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- B2B
- Automation
- Data
- Italy
---
