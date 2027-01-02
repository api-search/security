---
api_specs:
- filename: rasayel-channels-api-openapi.yml
  format: yaml
  label: Rasayel Channels API
  slug: rasayel-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-channels-api-openapi.yml
- filename: rasayel-contacts-api-openapi.yml
  format: yaml
  label: Rasayel Contacts API
  slug: rasayel-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-contacts-api-openapi.yml
- filename: rasayel-conversations-api-openapi.yml
  format: yaml
  label: Rasayel Conversations API
  slug: rasayel-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-conversations-api-openapi.yml
- filename: rasayel-messages-api-openapi.yml
  format: yaml
  label: Rasayel Messages API
  slug: rasayel-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-messages-api-openapi.yml
- filename: rasayel-properties-api-openapi.yml
  format: yaml
  label: Rasayel Properties API
  slug: rasayel-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-properties-api-openapi.yml
- filename: rasayel-tags-api-openapi.yml
  format: yaml
  label: Rasayel Tags API
  slug: rasayel-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-tags-api-openapi.yml
- filename: rasayel-templates-api-openapi.yml
  format: yaml
  label: Rasayel Templates API
  slug: rasayel-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasayel/openapi/rasayel-templates-api-openapi.yml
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
  domain: rasayel.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - postman
hosts:
- cert_expires: Mar  2 04:35:33 2027 GMT
  host: rasayel.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:50:28 2027 GMT
  host: rest.developers.rasayel.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.rasayel.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rasayel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rasayel, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rasayel
provider_slug: rasayel
slug: rasayel-domain-security
source_filename: rasayel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rasayel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:35:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rest.developers.rasayel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:50:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rasayel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rasayel.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - postman\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rasayel/security/rasayel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WhatsApp
- Messaging
- Business Messaging
- Sales
- CRM
- Customer Communication
- Conversational Commerce
---
