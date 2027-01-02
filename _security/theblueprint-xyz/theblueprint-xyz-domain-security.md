---
api_specs:
- filename: theblueprint-xyz-autopilot-api-openapi.yml
  format: yaml
  label: Blueprint Autopilot API
  slug: theblueprint-xyz-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-autopilot-api-openapi.yml
- filename: theblueprint-xyz-intelligence-api-openapi.yml
  format: yaml
  label: Blueprint Intelligence API
  slug: theblueprint-xyz-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-intelligence-api-openapi.yml
- filename: theblueprint-xyz-platform-api-openapi.yml
  format: yaml
  label: Blueprint Platform API
  slug: theblueprint-xyz-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-platform-api-openapi.yml
- filename: theblueprint-xyz-staking-api-openapi.yml
  format: yaml
  label: Blueprint Staking API
  slug: theblueprint-xyz-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-staking-api-openapi.yml
- filename: theblueprint-xyz-support-api-openapi.yml
  format: yaml
  label: Blueprint Support API
  slug: theblueprint-xyz-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-support-api-openapi.yml
- filename: theblueprint-xyz-utility-api-openapi.yml
  format: yaml
  label: Blueprint Utility API
  slug: theblueprint-xyz-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-utility-api-openapi.yml
- filename: theblueprint-xyz-validator-api-openapi.yml
  format: yaml
  label: Blueprint Validator API
  slug: theblueprint-xyz-validator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-validator-api-openapi.yml
- filename: theblueprint-xyz-verification-api-openapi.yml
  format: yaml
  label: Blueprint Verification API
  slug: theblueprint-xyz-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-verification-api-openapi.yml
- filename: theblueprint-xyz-wallet-api-openapi.yml
  format: yaml
  label: Blueprint Wallet API
  slug: theblueprint-xyz-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-wallet-api-openapi.yml
- filename: theblueprint-xyz-webhooks-api-openapi.yml
  format: yaml
  label: Blueprint Webhooks API
  slug: theblueprint-xyz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theblueprint-xyz/openapi/theblueprint-xyz-webhooks-api-openapi.yml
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
  domain: theblueprint.xyz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 10 01:53:25 2027 GMT
  host: theblueprint.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 22:27:30 2027 GMT
  host: solentic.theblueprint.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Blueprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blueprint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blueprint
provider_slug: theblueprint-xyz
slug: theblueprint-xyz-domain-security
source_filename: theblueprint-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theblueprint.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:53:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: solentic.theblueprint.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 22:27:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theblueprint.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theblueprint-xyz/security/theblueprint-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Digital Assets
- Portfolio Management
- Staking
---
