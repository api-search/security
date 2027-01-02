---
api_specs:
- filename: resend-audiences-api-openapi.yml
  format: yaml
  label: Resend Audiences API
  slug: resend-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-audiences-api-openapi.yml
- filename: resend-broadcasts-api-openapi.yml
  format: yaml
  label: Resend Broadcasts API
  slug: resend-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-broadcasts-api-openapi.yml
- filename: resend-domains-api-openapi.yml
  format: yaml
  label: Resend Domains API
  slug: resend-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-domains-api-openapi.yml
- filename: resend-emails-api-openapi.yml
  format: yaml
  label: Resend Emails API
  slug: resend-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-emails-api-openapi.yml
- filename: resend-send-api-openapi.yml
  format: yaml
  label: Resend Send API
  slug: resend-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-send-api-openapi.yml
- filename: resend-apis-api-openapi.yml
  format: yaml
  label: Resend APIS API
  slug: resend-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-apis-api-openapi.yml
- filename: resend-api-keys-api-openapi.yml
  format: yaml
  label: Resend API keys API
  slug: resend-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-api-keys-api-openapi.yml
- filename: resend-automations-api-openapi.yml
  format: yaml
  label: Resend Automations API
  slug: resend-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-automations-api-openapi.yml
- filename: resend-contact-properties-api-openapi.yml
  format: yaml
  label: Resend Contact Properties API
  slug: resend-contact-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-contact-properties-api-openapi.yml
- filename: resend-contacts-api-openapi.yml
  format: yaml
  label: Resend Contacts API
  slug: resend-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-contacts-api-openapi.yml
- filename: resend-events-api-openapi.yml
  format: yaml
  label: Resend Events API
  slug: resend-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-events-api-openapi.yml
- filename: resend-logs-api-openapi.yml
  format: yaml
  label: Resend Logs API
  slug: resend-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-logs-api-openapi.yml
- filename: resend-receiving-emails-api-openapi.yml
  format: yaml
  label: Resend Receiving Emails API
  slug: resend-receiving-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-receiving-emails-api-openapi.yml
- filename: resend-segments-api-openapi.yml
  format: yaml
  label: Resend Segments API
  slug: resend-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-segments-api-openapi.yml
- filename: resend-templates-api-openapi.yml
  format: yaml
  label: Resend Templates API
  slug: resend-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-templates-api-openapi.yml
- filename: resend-topics-api-openapi.yml
  format: yaml
  label: Resend Topics API
  slug: resend-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-topics-api-openapi.yml
- filename: resend-webhooks-api-openapi.yml
  format: yaml
  label: Resend Webhooks API
  slug: resend-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resend/openapi/resend-webhooks-api-openapi.yml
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
  domain: resend.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - postman
  - stripe
hosts:
- cert_expires: Feb 26 11:12:26 2027 GMT
  host: www.resend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 16:55:19 2027 GMT
  host: resend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 02:48:23 2027 GMT
  host: api.resend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Resend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resend, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Resend
provider_slug: resend
slug: resend-domain-security
source_filename: resend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.resend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:12:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: resend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.resend.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:48:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: resend.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resend/security/resend-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Developer Tools
- Transactional Email
- Marketing Email
---
