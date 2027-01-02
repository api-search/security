---
api_specs:
- filename: rainbow-applications-api-openapi.yml
  format: yaml
  label: Rainbow Applications API
  slug: rainbow-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-applications-api-openapi.yml
- filename: rainbow-authentication-api-openapi.yml
  format: yaml
  label: Rainbow Authentication API
  slug: rainbow-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-authentication-api-openapi.yml
- filename: rainbow-bubbles-api-openapi.yml
  format: yaml
  label: Rainbow Bubbles API
  slug: rainbow-bubbles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-bubbles-api-openapi.yml
- filename: rainbow-contacts-api-openapi.yml
  format: yaml
  label: Rainbow Contacts API
  slug: rainbow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-contacts-api-openapi.yml
- filename: rainbow-conversations-api-openapi.yml
  format: yaml
  label: Rainbow Conversations API
  slug: rainbow-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-conversations-api-openapi.yml
- filename: rainbow-messages-api-openapi.yml
  format: yaml
  label: Rainbow Messages API
  slug: rainbow-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-messages-api-openapi.yml
- filename: rainbow-users-api-openapi.yml
  format: yaml
  label: Rainbow Users API
  slug: rainbow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbow/openapi/rainbow-users-api-openapi.yml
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
  domain: openrainbow.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 19:21:06 2027 GMT
  host: www.openrainbow.com
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: developers.openrainbow.com
  hsts: true
  hsts_max_age: 315360000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: openrainbow.com
  hsts: true
  hsts_max_age: 157680000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rainbow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rainbow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rainbow
provider_slug: rainbow
slug: rainbow-domain-security
source_filename: rainbow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openrainbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 19:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\n- host: developers.openrainbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 315360000\n- host: openrainbow.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 157680000\ndomains:\n- domain: openrainbow.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rainbow/security/rainbow-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Communications
- CPaaS
- Chat
- Voice
- Video
- Telephony
- Messaging
- Collaboration
- Unified Communications
---
