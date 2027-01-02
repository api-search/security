---
api_specs:
- filename: kobiton-apps-api-openapi.yml
  format: yaml
  label: Kobiton Apps API
  slug: kobiton-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-apps-api-openapi.yml
- filename: kobiton-devices-api-openapi.yml
  format: yaml
  label: Kobiton Devices API
  slug: kobiton-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-devices-api-openapi.yml
- filename: kobiton-organization-api-openapi.yml
  format: yaml
  label: Kobiton Organization API
  slug: kobiton-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-organization-api-openapi.yml
- filename: kobiton-scriptless-automation-api-openapi.yml
  format: yaml
  label: Kobiton Scriptless Automation API
  slug: kobiton-scriptless-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-scriptless-automation-api-openapi.yml
- filename: kobiton-sessions-api-openapi.yml
  format: yaml
  label: Kobiton Sessions API
  slug: kobiton-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-sessions-api-openapi.yml
- filename: kobiton-datasets-api-openapi.yml
  format: yaml
  label: Kobiton Datasets API
  slug: kobiton-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kobiton/openapi/kobiton-datasets-api-openapi.yml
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
  domain: kobiton.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 19 08:57:24 2027 GMT
  host: kobiton.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: docs.kobiton.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api.kobiton.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kobiton Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kobiton, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kobiton
provider_slug: kobiton
slug: kobiton-domain-security
source_filename: kobiton-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kobiton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 08:57:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kobiton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: false\n- host: api.kobiton.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kobiton.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kobiton/security/kobiton-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile Testing
- Test Runs
- Device Cloud
- Real Devices
- Appium
- Automation Testing
- Visual Testing
- QA
- Mobile
---
