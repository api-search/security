---
api_specs:
- filename: missive-analytics-api-openapi.yml
  format: yaml
  label: Missive Analytics API
  slug: missive-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-analytics-api-openapi.yml
- filename: missive-contact-books-api-openapi.yml
  format: yaml
  label: Missive Contact Books API
  slug: missive-contact-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-contact-books-api-openapi.yml
- filename: missive-contact-groups-api-openapi.yml
  format: yaml
  label: Missive Contact Groups API
  slug: missive-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-contact-groups-api-openapi.yml
- filename: missive-contacts-api-openapi.yml
  format: yaml
  label: Missive Contacts API
  slug: missive-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-contacts-api-openapi.yml
- filename: missive-conversations-api-openapi.yml
  format: yaml
  label: Missive Conversations API
  slug: missive-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-conversations-api-openapi.yml
- filename: missive-drafts-api-openapi.yml
  format: yaml
  label: Missive Drafts API
  slug: missive-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-drafts-api-openapi.yml
- filename: missive-messages-api-openapi.yml
  format: yaml
  label: Missive Messages API
  slug: missive-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/missive/openapi/missive-messages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: missiveapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: missiveapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: public.missiveapp.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Missive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Missive, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Missive
provider_slug: missive
slug: missive-domain-security
source_filename: missive-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: missiveapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public.missiveapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: missiveapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/missive/security/missive-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Team Inbox
- Collaboration
- Email
- Messaging
- Conversations
- Contacts
- Webhook
- Automation
- REST API
---
