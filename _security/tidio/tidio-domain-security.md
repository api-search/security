---
api_specs:
- filename: tidio-contacts-api-openapi.yml
  format: yaml
  label: Tidio Contacts API
  slug: tidio-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-contacts-api-openapi.yml
- filename: tidio-departments-api-openapi.yml
  format: yaml
  label: Tidio Departments API
  slug: tidio-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-departments-api-openapi.yml
- filename: tidio-lyro-api-openapi.yml
  format: yaml
  label: Tidio Lyro API
  slug: tidio-lyro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-lyro-api-openapi.yml
- filename: tidio-operators-api-openapi.yml
  format: yaml
  label: Tidio Operators API
  slug: tidio-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-operators-api-openapi.yml
- filename: tidio-products-api-openapi.yml
  format: yaml
  label: Tidio Products API
  slug: tidio-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-products-api-openapi.yml
- filename: tidio-project-api-openapi.yml
  format: yaml
  label: Tidio Project API
  slug: tidio-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-project-api-openapi.yml
- filename: tidio-tickets-api-openapi.yml
  format: yaml
  label: Tidio Tickets API
  slug: tidio-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tidio/openapi/tidio-tickets-api-openapi.yml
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
  domain: tidio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - hubspot
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tidio.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 07:48:49 2027 GMT
  host: www.tidio.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 14 16:19:23 2027 GMT
  host: developers.tidio.com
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
- host: api.tidio.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tidio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tidio, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tidio
provider_slug: tidio
slug: tidio-domain-security
source_filename: tidio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tidio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 07:48:49 2027 GMT\n  hsts: false\n- host: developers.tidio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 16:19:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tidio.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tidio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n- domain: tidio.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tidio/security/tidio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Live Chat
- Chatbots
- Customer Service
- Artificial Intelligence
- Help Desk
- Ticketing
- Conversations
- Contacts
- Webhook
- Widgets
- Conversational AI
---
