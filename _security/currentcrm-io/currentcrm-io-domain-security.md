---
api_specs:
- filename: currentcrm-io-activity-api-openapi.yml
  format: yaml
  label: Current Activity API
  slug: currentcrm-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-activity-api-openapi.yml
- filename: currentcrm-io-calls-api-openapi.yml
  format: yaml
  label: Current Calls API
  slug: currentcrm-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-calls-api-openapi.yml
- filename: currentcrm-io-me-api-openapi.yml
  format: yaml
  label: Current Me API
  slug: currentcrm-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-me-api-openapi.yml
- filename: currentcrm-io-numbers-api-openapi.yml
  format: yaml
  label: Current Numbers API
  slug: currentcrm-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-numbers-api-openapi.yml
- filename: currentcrm-io-people-api-openapi.yml
  format: yaml
  label: Current People API
  slug: currentcrm-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-people-api-openapi.yml
- filename: currentcrm-io-prospects-api-openapi.yml
  format: yaml
  label: Current Prospects API
  slug: currentcrm-io-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-prospects-api-openapi.yml
- filename: currentcrm-io-webhooks-api-openapi.yml
  format: yaml
  label: Current Webhooks API
  slug: currentcrm-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: currentcrm.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 20:03:47 2027 GMT
  host: currentcrm.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Current Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Current, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Current
provider_slug: currentcrm-io
slug: currentcrm-io-domain-security
source_filename: currentcrm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: currentcrm.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:03:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: currentcrm.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/currentcrm-io/security/currentcrm-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- CRM
- Sales
- Power Dialer
- Cold-Calling
- Telephony
- MCP
- Webhook
---
