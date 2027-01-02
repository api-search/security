---
api_specs:
- filename: truvideo-authentication-api-openapi.yml
  format: yaml
  label: TruVideo Authentication API
  slug: truvideo-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-authentication-api-openapi.yml
- filename: truvideo-chat-api-openapi.yml
  format: yaml
  label: TruVideo Chat API
  slug: truvideo-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-chat-api-openapi.yml
- filename: truvideo-customers-api-openapi.yml
  format: yaml
  label: TruVideo Customers API
  slug: truvideo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-customers-api-openapi.yml
- filename: truvideo-dealers-api-openapi.yml
  format: yaml
  label: TruVideo Dealers API
  slug: truvideo-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-dealers-api-openapi.yml
- filename: truvideo-files-api-openapi.yml
  format: yaml
  label: TruVideo Files API
  slug: truvideo-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-files-api-openapi.yml
- filename: truvideo-messages-api-openapi.yml
  format: yaml
  label: TruVideo Messages API
  slug: truvideo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-messages-api-openapi.yml
- filename: truvideo-repair-orders-api-openapi.yml
  format: yaml
  label: TruVideo Repair Orders API
  slug: truvideo-repair-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-repair-orders-api-openapi.yml
- filename: truvideo-reports-api-openapi.yml
  format: yaml
  label: TruVideo Reports API
  slug: truvideo-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-reports-api-openapi.yml
- filename: truvideo-support-api-openapi.yml
  format: yaml
  label: TruVideo Support API
  slug: truvideo-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-support-api-openapi.yml
- filename: truvideo-users-api-openapi.yml
  format: yaml
  label: TruVideo Users API
  slug: truvideo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-users-api-openapi.yml
- filename: truvideo-videos-api-openapi.yml
  format: yaml
  label: TruVideo Videos API
  slug: truvideo-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truvideo/openapi/truvideo-videos-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: truvideo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 21:45:51 2027 GMT
  host: truvideo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: app.truvideo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: dev.truvideo.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TruVideo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TruVideo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TruVideo
provider_slug: truvideo
slug: truvideo-domain-security
source_filename: truvideo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truvideo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:45:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.truvideo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: false\n- host: dev.truvideo.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: truvideo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truvideo/security/truvideo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- Video
- Messaging
- Automotive
- Communications
- SDK
- Video Intelligence
---
