---
api_specs:
- filename: tripetto-forms-api-openapi.yml
  format: yaml
  label: Tripetto Forms API
  slug: tripetto-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripetto/openapi/tripetto-forms-api-openapi.yml
- filename: tripetto-responses-api-openapi.yml
  format: yaml
  label: Tripetto Responses API
  slug: tripetto-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripetto/openapi/tripetto-responses-api-openapi.yml
- filename: tripetto-webhooks-api-openapi.yml
  format: yaml
  label: Tripetto Webhooks API
  slug: tripetto-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripetto/openapi/tripetto-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tripetto.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 08:45:05 2027 GMT
  host: tripetto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tripetto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tripetto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Tripetto
provider_slug: tripetto
slug: tripetto-domain-security
source_filename: tripetto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tripetto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:45:05 2027 GMT\n  hsts: false\ndomains:\n- domain: tripetto.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tripetto/security/tripetto-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Forms
- Surveys
- Form Builder
- No-Code
- SDK
- Webhook
---
