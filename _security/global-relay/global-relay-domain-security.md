---
api_specs:
- filename: global-relay-conversations-api-openapi.yml
  format: yaml
  label: Global Relay Conversations API
  slug: global-relay-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-relay/openapi/global-relay-conversations-api-openapi.yml
- filename: global-relay-email-api-openapi.yml
  format: yaml
  label: Global Relay Email API
  slug: global-relay-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-relay/openapi/global-relay-email-api-openapi.yml
- filename: global-relay-events-api-openapi.yml
  format: yaml
  label: Global Relay Events API
  slug: global-relay-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-relay/openapi/global-relay-events-api-openapi.yml
- filename: global-relay-files-api-openapi.yml
  format: yaml
  label: Global Relay Files API
  slug: global-relay-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-relay/openapi/global-relay-files-api-openapi.yml
- filename: global-relay-voice-api-openapi.yml
  format: yaml
  label: Global Relay Voice API
  slug: global-relay-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-relay/openapi/global-relay-voice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: globalrelay.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - miro
  - stripe
  - zoom
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.globalrelay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: developers.globalrelay.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: conversations.api.globalrelay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Global Relay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Global Relay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Global Relay
provider_slug: global-relay
slug: global-relay-domain-security
source_filename: global-relay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.globalrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.globalrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: false\n- host: conversations.api.globalrelay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: globalrelay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - miro\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/global-relay/security/global-relay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Archiving
- Compliance
- Data Retention
- Email Security
- Regulatory Compliance
---
