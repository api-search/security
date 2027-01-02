---
api_specs:
- filename: phone-harness-account-api-openapi.yml
  format: yaml
  label: Phone Harness Account API
  slug: phone-harness-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-account-api-openapi.yml
- filename: phone-harness-adb-api-openapi.yml
  format: yaml
  label: Phone Harness ADB API
  slug: phone-harness-adb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-adb-api-openapi.yml
- filename: phone-harness-history-api-openapi.yml
  format: yaml
  label: Phone Harness History API
  slug: phone-harness-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-history-api-openapi.yml
- filename: phone-harness-imessage-api-openapi.yml
  format: yaml
  label: Phone Harness I Message API
  slug: phone-harness-imessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-imessage-api-openapi.yml
- filename: phone-harness-phone-api-openapi.yml
  format: yaml
  label: Phone Harness Phone API
  slug: phone-harness-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-phone-api-openapi.yml
- filename: phone-harness-service-api-openapi.yml
  format: yaml
  label: Phone Harness Service API
  slug: phone-harness-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-service-api-openapi.yml
- filename: phone-harness-sessions-api-openapi.yml
  format: yaml
  label: Phone Harness Sessions API
  slug: phone-harness-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phone-harness.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 10 17:24:38 2027 GMT
  host: phone-harness.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Phone Harness Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phone Harness, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Phone Harness
provider_slug: phone-harness
slug: phone-harness-domain-security
source_filename: phone-harness-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phone-harness.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 17:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: phone-harness.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phone-harness/security/phone-harness-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile Devices
- Cloud Phones
- Android
- I Phone
- I Message
- AI Agents
- Device Automation
- MCP
---
