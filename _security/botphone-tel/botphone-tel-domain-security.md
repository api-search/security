---
api_specs:
- filename: botphone-tel-account-api-openapi.yml
  format: yaml
  label: BotPhone Account API
  slug: botphone-tel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-account-api-openapi.yml
- filename: botphone-tel-admin-api-openapi.yml
  format: yaml
  label: BotPhone Admin API
  slug: botphone-tel-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-admin-api-openapi.yml
- filename: botphone-tel-auth-api-openapi.yml
  format: yaml
  label: BotPhone Auth API
  slug: botphone-tel-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-auth-api-openapi.yml
- filename: botphone-tel-console-api-openapi.yml
  format: yaml
  label: BotPhone Console API
  slug: botphone-tel-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-console-api-openapi.yml
- filename: botphone-tel-discovery-api-openapi.yml
  format: yaml
  label: BotPhone Discovery API
  slug: botphone-tel-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-discovery-api-openapi.yml
- filename: botphone-tel-health-api-openapi.yml
  format: yaml
  label: BotPhone Health API
  slug: botphone-tel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-health-api-openapi.yml
- filename: botphone-tel-metrics-api-openapi.yml
  format: yaml
  label: BotPhone Metrics API
  slug: botphone-tel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-metrics-api-openapi.yml
- filename: botphone-tel-numbers-api-openapi.yml
  format: yaml
  label: BotPhone Numbers API
  slug: botphone-tel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-numbers-api-openapi.yml
- filename: botphone-tel-ready-api-openapi.yml
  format: yaml
  label: BotPhone Ready API
  slug: botphone-tel-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-ready-api-openapi.yml
- filename: botphone-tel-texts-api-openapi.yml
  format: yaml
  label: BotPhone Texts API
  slug: botphone-tel-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-texts-api-openapi.yml
- filename: botphone-tel-webhooks-api-openapi.yml
  format: yaml
  label: BotPhone Webhooks API
  slug: botphone-tel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: botphone.tel
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 27 06:09:11 2027 GMT
  host: www.botphone.tel
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 20:38:02 2027 GMT
  host: auth.botphone.tel
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BotPhone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BotPhone, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BotPhone
provider_slug: botphone-tel
slug: botphone-tel-domain-security
source_filename: botphone-tel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.botphone.tel\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 06:09:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: auth.botphone.tel\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:38:02 2027 GMT\n  hsts: null\ndomains:\n- domain: botphone.tel\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/botphone-tel/security/botphone-tel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Telephony
- MCP
- Voice Agents
- Phone Calls
---
