---
api_specs:
- filename: T17KeScV
  format: yaml
  label: Appgain OmniChannel Messaging API
  slug: appgain-omnichannel-messaging-api
  spec_type: Postman
  url: https://documenter.getpostman.com/view/4679101/T17KeScV?version=latest
- filename: appgain-omnichannel.postman_collection.json
  format: json
  label: Appgain Notify API
  slug: appgain-notify-api
  spec_type: Postman
  url: https://artifacts.apis.io/appgain/postman/appgain-omnichannel.postman_collection.json
- filename: appgain-omnichannel.postman_collection.json
  format: json
  label: Appgain Automator API
  slug: appgain-automator-api
  spec_type: Postman
  url: https://artifacts.apis.io/appgain/postman/appgain-omnichannel.postman_collection.json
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
  domain: appgain.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Jan 26 09:52:51 2027 GMT
  host: appgain.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 15:18:29 2027 GMT
  host: apidocs.appgain.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 11:09:32 2027 GMT
  host: api.appgain.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Appgain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appgain, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Appgain
provider_slug: appgain
slug: appgain-domain-security
source_filename: appgain-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appgain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:52:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apidocs.appgain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:18:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.appgain.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:09:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: appgain.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appgain/security/appgain-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile Marketing
- Marketing Automation
- Omnichannel Messaging
- Push Notifications
- SMS
- Email
- WhatsApp
- Customer Data Platform
- Deep Linking
- Customer Engagement
- AI Agents
- Conversational AI
- MENA
---
