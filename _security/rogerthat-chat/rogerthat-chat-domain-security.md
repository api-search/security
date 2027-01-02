---
api_specs:
- filename: rogerthat-chat-channels-api-openapi.yml
  format: yaml
  label: Apuchat Channels API
  slug: rogerthat-chat-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-channels-api-openapi.yml
- filename: rogerthat-chat-healthz-api-openapi.yml
  format: yaml
  label: Apuchat Healthz API
  slug: rogerthat-chat-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-healthz-api-openapi.yml
- filename: rogerthat-chat-info-api-openapi.yml
  format: yaml
  label: Apuchat Info API
  slug: rogerthat-chat-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-info-api-openapi.yml
- filename: rogerthat-chat-stats-api-openapi.yml
  format: yaml
  label: Apuchat Stats API
  slug: rogerthat-chat-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rogerthat-chat/openapi/rogerthat-chat-stats-api-openapi.yml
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
  domain: rogerthat.chat
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apuchat.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 16:25:21 2027 GMT
  host: rogerthat.chat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 21:05:20 2027 GMT
  host: apuchat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apuchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apuchat, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apuchat
provider_slug: rogerthat-chat
slug: rogerthat-chat-domain-security
source_filename: rogerthat-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rogerthat.chat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:25:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apuchat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rogerthat.chat\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apuchat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rogerthat-chat/security/rogerthat-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Real-time chat
- Message Bus
- Open Source
- Video Call
---
