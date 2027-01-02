---
api_specs:
- filename: unipile-com-accounts-api-openapi.yml
  format: yaml
  label: unipile-com Accounts API
  slug: unipile-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-accounts-api-openapi.yml
- filename: unipile-com-calendars-api-openapi.yml
  format: yaml
  label: unipile-com Calendars API
  slug: unipile-com-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-calendars-api-openapi.yml
- filename: unipile-com-emails-api-openapi.yml
  format: yaml
  label: unipile-com Emails API
  slug: unipile-com-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-emails-api-openapi.yml
- filename: unipile-com-linkedin-specific-api-openapi.yml
  format: yaml
  label: unipile-com LinkedIn Specific API
  slug: unipile-com-linkedin-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-linkedin-specific-api-openapi.yml
- filename: unipile-com-messaging-api-openapi.yml
  format: yaml
  label: unipile-com Messaging API
  slug: unipile-com-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-messaging-api-openapi.yml
- filename: unipile-com-posts-api-openapi.yml
  format: yaml
  label: unipile-com Posts API
  slug: unipile-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-posts-api-openapi.yml
- filename: unipile-com-users-api-openapi.yml
  format: yaml
  label: unipile-com Users API
  slug: unipile-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-users-api-openapi.yml
- filename: unipile-com-webhooks-api-openapi.yml
  format: yaml
  label: unipile-com Webhooks API
  slug: unipile-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unipile-com/openapi/unipile-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unipile.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 27 06:28:08 2027 GMT
  host: unipile.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 03:09:53 2027 GMT
  host: developer.unipile.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 14 03:09:16 2027 GMT
  host: api1.unipile.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: unipile-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unipile-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: unipile-com
provider_slug: unipile-com
slug: unipile-com-domain-security
source_filename: unipile-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unipile.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:28:08 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.unipile.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 03:09:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api1.unipile.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 03:09:16 2027 GMT\n  hsts: null\ndomains:\n- domain: unipile.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unipile-com/security/unipile-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Messaging
- Integration
- Multi-Channel
- Communications
---
