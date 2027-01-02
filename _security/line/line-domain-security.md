---
api_specs:
- filename: line-channel-access-token-api-openapi.yml
  format: yaml
  label: LINE Channel Access Token API
  slug: line-channel-access-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-channel-access-token-api-openapi.yml
- filename: line-dummy-api-openapi.yml
  format: yaml
  label: LINE Dummy API
  slug: line-dummy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-dummy-api-openapi.yml
- filename: line-insight-api-openapi.yml
  format: yaml
  label: LINE Insight API
  slug: line-insight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-insight-api-openapi.yml
- filename: line-liff-api-openapi.yml
  format: yaml
  label: LINE Liff API
  slug: line-liff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-liff-api-openapi.yml
- filename: line-line-module-api-openapi.yml
  format: yaml
  label: LINE Module API
  slug: line-line-module-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-line-module-api-openapi.yml
- filename: line-line-module-attach-api-openapi.yml
  format: yaml
  label: LINE Module Attach API
  slug: line-line-module-attach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-line-module-attach-api-openapi.yml
- filename: line-manage-audience-api-openapi.yml
  format: yaml
  label: LINE Manage Audience API
  slug: line-manage-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-manage-audience-api-openapi.yml
- filename: line-manage-audience-blob-api-openapi.yml
  format: yaml
  label: LINE Manage Audience Blob API
  slug: line-manage-audience-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-manage-audience-blob-api-openapi.yml
- filename: line-messaging-api-api-openapi.yml
  format: yaml
  label: LINE Messaging API
  slug: line-messaging-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-messaging-api-api-openapi.yml
- filename: line-messaging-api-blob-api-openapi.yml
  format: yaml
  label: LINE Messaging API Blob API
  slug: line-messaging-api-blob-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-messaging-api-blob-api-openapi.yml
- filename: line-shop-api-openapi.yml
  format: yaml
  label: LINE Shop API
  slug: line-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/line/openapi/line-shop-api-openapi.yml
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
  domain: line.me
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: line.biz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 01:06:31 2027 GMT
  host: line.me
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 12 01:06:25 2027 GMT
  host: developers.line.biz
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  7 23:59:59 2027 GMT
  host: api.line.me
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LINE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LINE, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LINE
provider_slug: line
slug: line-domain-security
source_filename: line-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: line.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:06:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developers.line.biz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 01:06:25 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.line.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: line.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: line.biz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/line/security/line-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Chatbots
- Social Login
- Mini Apps
- Marketing
- Webhook
- OpenID Connect
- Audiences
- Analytics
- Japan
---
