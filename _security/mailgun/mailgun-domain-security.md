---
api_specs:
- filename: mailgun-domains-api-openapi.yml
  format: yaml
  label: Mailgun Domains API
  slug: mailgun-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-domains-api-openapi.yml
- filename: mailgun-events-api-openapi.yml
  format: yaml
  label: Mailgun Events API
  slug: mailgun-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-events-api-openapi.yml
- filename: mailgun-mailing-lists-api-openapi.yml
  format: yaml
  label: Mailgun Mailing Lists API
  slug: mailgun-mailing-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-mailing-lists-api-openapi.yml
- filename: mailgun-messages-api-openapi.yml
  format: yaml
  label: Mailgun Messages API
  slug: mailgun-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-messages-api-openapi.yml
- filename: mailgun-routes-api-openapi.yml
  format: yaml
  label: Mailgun Routes API
  slug: mailgun-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-routes-api-openapi.yml
- filename: mailgun-suppressions-api-openapi.yml
  format: yaml
  label: Mailgun Suppressions API
  slug: mailgun-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-suppressions-api-openapi.yml
- filename: mailgun-webhooks-api-openapi.yml
  format: yaml
  label: Mailgun Webhooks API
  slug: mailgun-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailgun/openapi/mailgun-webhooks-api-openapi.yml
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
  domain: mailgun.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - stripe
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mailgun.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 12:53:42 2027 GMT
  host: www.mailgun.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  5 21:27:19 2027 GMT
  host: documentation.mailgun.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: api.mailgun.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mailgun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailgun, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mailgun
provider_slug: mailgun
slug: mailgun-domain-security
source_filename: mailgun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mailgun.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 12:53:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.mailgun.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:27:19 2027 GMT\n  hsts: false\n- host: api.mailgun.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mailgun.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mailgun.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailgun/security/mailgun-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Transactional Email
- SMTP
- Email Verification
- Email Delivery
- Messaging
---
