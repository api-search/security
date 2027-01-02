---
api_specs:
- filename: elastic-email-elastic-email-api-api-openapi.yml
  format: yaml
  label: Elastic Email Elastic Email API
  slug: elastic-email-elastic-email-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-elastic-email-api-api-openapi.yml
- filename: elastic-email-emails-api-openapi.yml
  format: yaml
  label: Elastic Email Emails API
  slug: elastic-email-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-emails-api-openapi.yml
- filename: elastic-email-hooks-api-openapi.yml
  format: yaml
  label: Elastic Email Hooks API
  slug: elastic-email-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-hooks-api-openapi.yml
- filename: elastic-email-webhook-api-openapi.yml
  format: yaml
  label: Elastic Email Webhook API
  slug: elastic-email-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastic-email/openapi/elastic-email-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:security@elasticemail.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elasticemail.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb  2 13:34:59 2027 GMT
  host: elasticemail.com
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
- cert_expires: Mar  9 23:41:15 2027 GMT
  host: api.elasticemail.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elastic Email Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elastic Email, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elastic Email
provider_slug: elastic-email
slug: elastic-email-domain-security
source_filename: elastic-email-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elasticemail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:34:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.elasticemail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:41:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elasticemail.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:security@elasticemail.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elastic-email/security/elastic-email-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Marketing
- Software-as-a-Service
---
