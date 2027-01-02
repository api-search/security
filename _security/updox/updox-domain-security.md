---
api_specs:
- filename: updox-address-book-api-openapi.yml
  format: yaml
  label: Updox Address Book API
  slug: updox-address-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/updox/openapi/updox-address-book-api-openapi.yml
- filename: updox-faxing-api-openapi.yml
  format: yaml
  label: Updox Faxing API
  slug: updox-faxing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/updox/openapi/updox-faxing-api-openapi.yml
- filename: updox-ping-api-openapi.yml
  format: yaml
  label: Updox Ping API
  slug: updox-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/updox/openapi/updox-ping-api-openapi.yml
- filename: updox-video-chat-api-openapi.yml
  format: yaml
  label: Updox Video Chat API
  slug: updox-video-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/updox/openapi/updox-video-chat-api-openapi.yml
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
  domain: updox.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - openai
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: updoxqa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  9 09:19:31 2027 GMT
  host: www.updox.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 00:12:54 2027 GMT
  host: help.updox.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: updoxqa.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Updox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Updox, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Updox
provider_slug: updox
slug: updox-domain-security
source_filename: updox-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.updox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:19:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.updox.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:12:54 2027 GMT\n  hsts: false\n- host: updoxqa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: updox.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: updoxqa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/updox/security/updox-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Patient Engagement
- Secure Messaging
- Electronic Fax
- Telehealth
- Document Management
- HIPAA
- Ever Commerce
---
