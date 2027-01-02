---
api_specs:
- filename: thrivedesk-attachments-api-openapi.yml
  format: yaml
  label: ThriveDesk Attachments API
  slug: thrivedesk-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-attachments-api-openapi.yml
- filename: thrivedesk-business-hours-api-openapi.yml
  format: yaml
  label: ThriveDesk Business Hours API
  slug: thrivedesk-business-hours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-business-hours-api-openapi.yml
- filename: thrivedesk-contacts-api-openapi.yml
  format: yaml
  label: ThriveDesk Contacts API
  slug: thrivedesk-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-contacts-api-openapi.yml
- filename: thrivedesk-conversations-api-openapi.yml
  format: yaml
  label: ThriveDesk Conversations API
  slug: thrivedesk-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-conversations-api-openapi.yml
- filename: thrivedesk-holidays-api-openapi.yml
  format: yaml
  label: ThriveDesk Holidays API
  slug: thrivedesk-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-holidays-api-openapi.yml
- filename: thrivedesk-inboxes-api-openapi.yml
  format: yaml
  label: ThriveDesk Inboxes API
  slug: thrivedesk-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-inboxes-api-openapi.yml
- filename: thrivedesk-knowledge-base-api-openapi.yml
  format: yaml
  label: ThriveDesk Knowledge Base API
  slug: thrivedesk-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-knowledge-base-api-openapi.yml
- filename: thrivedesk-messages-and-notes-api-openapi.yml
  format: yaml
  label: ThriveDesk Messages and Notes API
  slug: thrivedesk-messages-and-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-messages-and-notes-api-openapi.yml
- filename: thrivedesk-misc-api-openapi.yml
  format: yaml
  label: ThriveDesk Misc API
  slug: thrivedesk-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-misc-api-openapi.yml
- filename: thrivedesk-reports-api-openapi.yml
  format: yaml
  label: ThriveDesk Reports API
  slug: thrivedesk-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-reports-api-openapi.yml
- filename: thrivedesk-saved-replies-api-openapi.yml
  format: yaml
  label: ThriveDesk Saved Replies API
  slug: thrivedesk-saved-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-saved-replies-api-openapi.yml
- filename: thrivedesk-tags-api-openapi.yml
  format: yaml
  label: ThriveDesk Tags API
  slug: thrivedesk-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-tags-api-openapi.yml
- filename: thrivedesk-users-api-openapi.yml
  format: yaml
  label: ThriveDesk Users API
  slug: thrivedesk-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thrivedesk/openapi/thrivedesk-users-api-openapi.yml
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
  domain: thrivedesk.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 09:16:13 2027 GMT
  host: www.thrivedesk.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 16 07:13:31 2027 GMT
  host: developer.thrivedesk.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 29 09:19:24 2027 GMT
  host: api.thrivedesk.com
  hsts: true
  hsts_max_age: 15552000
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
name: ThriveDesk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThriveDesk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThriveDesk
provider_slug: thrivedesk
slug: thrivedesk-domain-security
source_filename: thrivedesk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thrivedesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:16:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developer.thrivedesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 07:13:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.thrivedesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:19:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: thrivedesk.com\n  dnssec: false\n  dnssec_validated: false\n \
  \ caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thrivedesk/security/thrivedesk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Customer Service
- Artificial Intelligence
- Chatbots
- E-Commerce
- Help Desk
---
