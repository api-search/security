---
api_specs:
- filename: emailconnect-api-v1-emails-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI API v1 - Emails API
  slug: emailconnect-api-v1-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-api-v1-emails-api-openapi.yml
- filename: emailconnect-api-v1-logs-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI API v1 - Logs API
  slug: emailconnect-api-v1-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-api-v1-logs-api-openapi.yml
- filename: emailconnect-api-v1-metrics-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI API v1 - Metrics API
  slug: emailconnect-api-v1-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-api-v1-metrics-api-openapi.yml
- filename: emailconnect-user-aliases-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI User Aliases API
  slug: emailconnect-user-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-user-aliases-api-openapi.yml
- filename: emailconnect-user-domains-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI User Domains API
  slug: emailconnect-user-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-user-domains-api-openapi.yml
- filename: emailconnect-user-webhooks-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI User Webhooks API
  slug: emailconnect-user-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-user-webhooks-api-openapi.yml
- filename: emailconnect-webhook-alias-api-openapi.yml
  format: yaml
  label: EmailConnect by XADI Webhook Alias API
  slug: emailconnect-webhook-alias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailconnect/openapi/emailconnect-webhook-alias-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:security@emailconnect.eu"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: emailconnect.eu
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 10:30:45 2027 GMT
  host: emailconnect.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 15:06:06 2027 GMT
  host: app.emailconnect.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EmailConnect by XADI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EmailConnect by XADI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: EmailConnect by XADI
provider_slug: emailconnect
slug: emailconnect-domain-security
source_filename: emailconnect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: emailconnect.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:30:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.emailconnect.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:06:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: emailconnect.eu\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:security@emailconnect.eu\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emailconnect/security/emailconnect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email
- Webhook
- EU
- Compliance
---
