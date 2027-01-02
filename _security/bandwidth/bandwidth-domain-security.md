---
api_specs:
- filename: bandwidth-calls-api-openapi.yml
  format: yaml
  label: Bandwidth Calls API
  slug: bandwidth-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-calls-api-openapi.yml
- filename: bandwidth-conferences-api-openapi.yml
  format: yaml
  label: Bandwidth Conferences API
  slug: bandwidth-conferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-conferences-api-openapi.yml
- filename: bandwidth-emergency-notification-recipients-api-openapi.yml
  format: yaml
  label: Bandwidth Emergency Notification Recipients API
  slug: bandwidth-emergency-notification-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-emergency-notification-recipients-api-openapi.yml
- filename: bandwidth-endpoints-api-openapi.yml
  format: yaml
  label: Bandwidth Endpoints API
  slug: bandwidth-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-endpoints-api-openapi.yml
- filename: bandwidth-locations-api-openapi.yml
  format: yaml
  label: Bandwidth Locations API
  slug: bandwidth-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-locations-api-openapi.yml
- filename: bandwidth-media-api-openapi.yml
  format: yaml
  label: Bandwidth Media API
  slug: bandwidth-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-media-api-openapi.yml
- filename: bandwidth-messages-api-openapi.yml
  format: yaml
  label: Bandwidth Messages API
  slug: bandwidth-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-messages-api-openapi.yml
- filename: bandwidth-recordings-api-openapi.yml
  format: yaml
  label: Bandwidth Recordings API
  slug: bandwidth-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bandwidth/openapi/bandwidth-recordings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bandwidth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - miro
  - openai
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Feb 12 16:13:07 2027 GMT
  host: www.bandwidth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: dev.bandwidth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 00:47:18 2027 GMT
  host: voice.bandwidth.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bandwidth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bandwidth, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bandwidth
provider_slug: bandwidth
slug: bandwidth-domain-security
source_filename: bandwidth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bandwidth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.bandwidth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: voice.bandwidth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 00:47:18 2027 GMT\n  hsts: null\ndomains:\n- domain: bandwidth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n\
  \  - google\n  - miro\n  - openai\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bandwidth/security/bandwidth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Communications
- CPaaS
- Voice
- Messaging
- Telephony
- SMS
- MFA
- Telecommunications
---
