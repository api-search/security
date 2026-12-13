---
api_specs:
- filename: mailboxvalidator-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Single Email Validation API
  slug: mailboxvalidator-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-validation-api-openapi.yml
- filename: mailboxvalidator-free-email-api-openapi.yml
  format: yaml
  label: MailboxValidator Free Email Validation API
  slug: mailboxvalidator-free-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-free-email-api-openapi.yml
- filename: mailboxvalidator-disposable-email-api-openapi.yml
  format: yaml
  label: MailboxValidator Disposable Email Validation API
  slug: mailboxvalidator-disposable-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-disposable-email-api-openapi.yml
- filename: mailboxvalidator-disposable-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Disposable Email Validation API
  slug: mailboxvalidator-disposable-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-disposable-email-validation-api-openapi.yml
- filename: mailboxvalidator-free-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Free Email Validation API
  slug: mailboxvalidator-free-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-free-email-validation-api-openapi.yml
- filename: mailboxvalidator-single-email-validation-api-openapi.yml
  format: yaml
  label: MailboxValidator Single Email Validation API
  slug: mailboxvalidator-single-email-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailboxvalidator/openapi/mailboxvalidator-single-email-validation-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: mailboxvalidator.com
  spf: true
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.mailboxvalidator.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: mcp.mailboxvalidator.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 25 00:06:19 2027 GMT
  host: api.mailboxvalidator.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MailboxValidator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MailboxValidator, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MailboxValidator
provider_slug: mailboxvalidator
slug: mailboxvalidator-domain-security
source_filename: mailboxvalidator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mailboxvalidator.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.mailboxvalidator.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\n- host: api.mailboxvalidator.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 00:06:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mailboxvalidator.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailboxvalidator/security/mailboxvalidator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Email Verification
- Disposable Email
- Fraud Prevention
- Deliverability
- MCP
- Public APIs
---
