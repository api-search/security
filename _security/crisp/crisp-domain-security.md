---
api_specs:
- filename: crisp-asyncapi.yml
  format: yaml
  label: Crisp Realtime (Webhooks + RTM) v1
  slug: crisp-realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/crisp/asyncapi/crisp-asyncapi.yml
- filename: crisp-conversations-api-openapi.yml
  format: yaml
  label: Crisp Conversations API
  slug: crisp-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crisp/openapi/crisp-conversations-api-openapi.yml
- filename: crisp-website-api-openapi.yml
  format: yaml
  label: Crisp Website API
  slug: crisp-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crisp/openapi/crisp-website-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: crisp.chat
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 13:24:52 2027 GMT
  host: crisp.chat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:24:52 2027 GMT
  host: docs.crisp.chat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 13:24:52 2027 GMT
  host: api.crisp.chat
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Crisp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crisp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Crisp
provider_slug: crisp
slug: crisp-domain-security
source_filename: crisp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crisp.chat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:24:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.crisp.chat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:24:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.crisp.chat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:24:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crisp.chat\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crisp/security/crisp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Customer Service
- Live Chat
- Help Desk
- Messaging
- Chatbots
- Real-Time
---
