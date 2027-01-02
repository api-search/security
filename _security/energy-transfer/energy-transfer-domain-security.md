---
api_specs:
- filename: energy-transfer-nominations-api-openapi.yml
  format: yaml
  label: Energy Transfer Nominations API
  slug: energy-transfer-nominations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-transfer/openapi/energy-transfer-nominations-api-openapi.yml
- filename: energy-transfer-pipelines-api-openapi.yml
  format: yaml
  label: Energy Transfer Pipelines API
  slug: energy-transfer-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-transfer/openapi/energy-transfer-pipelines-api-openapi.yml
- filename: energy-transfer-schedules-api-openapi.yml
  format: yaml
  label: Energy Transfer Schedules API
  slug: energy-transfer-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-transfer/openapi/energy-transfer-schedules-api-openapi.yml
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
  domain: energytransfer.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - docusign
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Apr 11 01:25:55 2027 GMT
  host: energytransfer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 15:02:11 2027 GMT
  host: dev.messenger.energytransfer.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Energy Transfer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Energy Transfer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Energy Transfer
provider_slug: energy-transfer
slug: energy-transfer-domain-security
source_filename: energy-transfer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: energytransfer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 01:25:55 2027 GMT\n  hsts: null\n- host: dev.messenger.energytransfer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 15:02:11 2027 GMT\n  hsts: false\ndomains:\n- domain: energytransfer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energy-transfer/security/energy-transfer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Pipelines
- Midstream
- Gas Scheduling
- Fortune 100
- Oil and Gas
---
