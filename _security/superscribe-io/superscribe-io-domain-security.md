---
api_specs:
- filename: superscribe-io-company-calls-api-openapi.yml
  format: yaml
  label: Superscribe Company calls API
  slug: superscribe-io-company-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-company-calls-api-openapi.yml
- filename: superscribe-io-recordings-api-openapi.yml
  format: yaml
  label: Superscribe Recordings API
  slug: superscribe-io-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-recordings-api-openapi.yml
- filename: superscribe-io-reports-api-openapi.yml
  format: yaml
  label: Superscribe Reports API
  slug: superscribe-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-reports-api-openapi.yml
- filename: superscribe-io-webhooks-api-openapi.yml
  format: yaml
  label: Superscribe Webhooks API
  slug: superscribe-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-webhooks-api-openapi.yml
- filename: superscribe-io-work-log-api-openapi.yml
  format: yaml
  label: Superscribe Work log API
  slug: superscribe-io-work-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superscribe-io/openapi/superscribe-io-work-log-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superscribe.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 23:37:24 2027 GMT
  host: superscribe.io
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Superscribe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superscribe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Superscribe
provider_slug: superscribe-io
slug: superscribe-io-domain-security
source_filename: superscribe-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superscribe.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:37:24 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\ndomains:\n- domain: superscribe.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superscribe-io/security/superscribe-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Call Notes
- Productivity
- Mobile
---
