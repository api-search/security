---
api_specs:
- filename: comunix-comunix-api-api-openapi.yml
  format: yaml
  label: Comunix Comunix API
  slug: comunix-comunix-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-comunix-api-api-openapi.yml
- filename: comunix-incidents-api-openapi.yml
  format: yaml
  label: Comunix Incidents API
  slug: comunix-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-incidents-api-openapi.yml
- filename: comunix-register-api-openapi.yml
  format: yaml
  label: Comunix Register API
  slug: comunix-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-register-api-openapi.yml
- filename: comunix-sunshine-api-openapi.yml
  format: yaml
  label: Comunix Sunshine API
  slug: comunix-sunshine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-sunshine-api-openapi.yml
- filename: comunix-tickets-api-openapi.yml
  format: yaml
  label: Comunix Tickets API
  slug: comunix-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-tickets-api-openapi.yml
- filename: comunix-user-profiles-api-openapi.yml
  format: yaml
  label: Comunix User Profiles API
  slug: comunix-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-user-profiles-api-openapi.yml
- filename: comunix-users-api-openapi.yml
  format: yaml
  label: Comunix Users API
  slug: comunix-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getcomunix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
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
  domain: zendesk.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 29 20:16:40 2027 GMT
  host: www.getcomunix.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 17:59:55 2027 GMT
  host: developer.zendesk.com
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
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: status.zendesk.com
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
name: Comunix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Comunix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Comunix
provider_slug: comunix
slug: comunix-domain-security
source_filename: comunix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getcomunix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:16:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: developer.zendesk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:59:55 2027 GMT\n  hsts: false\n- host: status.zendesk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getcomunix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: zendesk.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/comunix/security/comunix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Social
- Live
- Video Chat
- Poker
---
