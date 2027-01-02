---
api_specs:
- filename: trainerize-client-data-api-openapi.yml
  format: yaml
  label: ABC Trainerize Client Data API
  slug: trainerize-client-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainerize/openapi/trainerize-client-data-api-openapi.yml
- filename: trainerize-clients-api-openapi.yml
  format: yaml
  label: ABC Trainerize Clients API
  slug: trainerize-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainerize/openapi/trainerize-clients-api-openapi.yml
- filename: trainerize-messaging-api-openapi.yml
  format: yaml
  label: ABC Trainerize Messaging API
  slug: trainerize-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainerize/openapi/trainerize-messaging-api-openapi.yml
- filename: trainerize-training-api-openapi.yml
  format: yaml
  label: ABC Trainerize Training API
  slug: trainerize-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainerize/openapi/trainerize-training-api-openapi.yml
- filename: trainerize-webhooks-api-openapi.yml
  format: yaml
  label: ABC Trainerize Webhooks API
  slug: trainerize-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainerize/openapi/trainerize-webhooks-api-openapi.yml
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
  domain: trainerize.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  4 13:12:51 2027 GMT
  host: www.trainerize.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:39:09 2027 GMT
  host: help.trainerize.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 13:12:51 2027 GMT
  host: api.trainerize.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ABC Trainerize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ABC Trainerize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ABC Trainerize
provider_slug: trainerize
slug: trainerize-domain-security
source_filename: trainerize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trainerize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:12:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.trainerize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:39:09 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.trainerize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 13:12:51 2027 GMT\n  hsts: null\ndomains:\n- domain: trainerize.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/trainerize/security/trainerize-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fitness
- Personal Training
- Coaching
- Fitness Software
- Client Management
- Software-as-a-Service
---
