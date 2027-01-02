---
api_specs:
- filename: respond-comments-api-openapi.yml
  format: yaml
  label: Respond.io Comments API
  slug: respond-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-comments-api-openapi.yml
- filename: respond-contacts-api-openapi.yml
  format: yaml
  label: Respond.io Contacts API
  slug: respond-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-contacts-api-openapi.yml
- filename: respond-conversations-api-openapi.yml
  format: yaml
  label: Respond.io Conversations API
  slug: respond-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-conversations-api-openapi.yml
- filename: respond-custom-fields-api-openapi.yml
  format: yaml
  label: Respond.io Custom Fields API
  slug: respond-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-custom-fields-api-openapi.yml
- filename: respond-messages-api-openapi.yml
  format: yaml
  label: Respond.io Messages API
  slug: respond-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-messages-api-openapi.yml
- filename: respond-tags-api-openapi.yml
  format: yaml
  label: Respond.io Tags API
  slug: respond-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respond/openapi/respond-tags-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: respond.io
  spf: true
hosts:
- cert_expires: Jan 26 20:39:55 2027 GMT
  host: respond.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 11 17:44:29 2027 GMT
  host: developers.respond.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.respond.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Respond.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Respond.io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Respond.io
provider_slug: respond
slug: respond-domain-security
source_filename: respond-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: respond.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:39:55 2027 GMT\n  hsts: false\n- host: developers.respond.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 17:44:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.respond.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: respond.io\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/respond/security/respond-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Messaging
- Omnichannel
- Customer Conversations
- WhatsApp
- Artificial Intelligence
---
