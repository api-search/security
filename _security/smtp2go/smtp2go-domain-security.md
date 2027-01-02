---
api_specs:
- filename: smtp2go-activity-api-openapi.yml
  format: yaml
  label: SMTP2GO Activity API
  slug: smtp2go-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-activity-api-openapi.yml
- filename: smtp2go-api-keys-api-openapi.yml
  format: yaml
  label: SMTP2GO API Keys API
  slug: smtp2go-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-api-keys-api-openapi.yml
- filename: smtp2go-sms-api-openapi.yml
  format: yaml
  label: SMTP2GO SMS API
  slug: smtp2go-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-sms-api-openapi.yml
- filename: smtp2go-smtp-users-api-openapi.yml
  format: yaml
  label: SMTP2GO SMTP Users API
  slug: smtp2go-smtp-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-smtp-users-api-openapi.yml
- filename: smtp2go-subaccounts-api-openapi.yml
  format: yaml
  label: SMTP2GO Subaccounts API
  slug: smtp2go-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-subaccounts-api-openapi.yml
- filename: smtp2go-suppressions-api-openapi.yml
  format: yaml
  label: SMTP2GO Suppressions API
  slug: smtp2go-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-suppressions-api-openapi.yml
- filename: smtp2go-templates-api-openapi.yml
  format: yaml
  label: SMTP2GO Templates API
  slug: smtp2go-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-templates-api-openapi.yml
- filename: smtp2go-webhooks-api-openapi.yml
  format: yaml
  label: SMTP2GO Webhooks API
  slug: smtp2go-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-webhooks-api-openapi.yml
- filename: smtp2go-allowed-recipients-api-openapi.yml
  format: yaml
  label: SMTP2GO ALLOWED RECIPIENTS API
  slug: smtp2go-allowed-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-allowed-recipients-api-openapi.yml
- filename: smtp2go-allowed-senders-api-openapi.yml
  format: yaml
  label: SMTP2GO ALLOWED SENDERS API
  slug: smtp2go-allowed-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-allowed-senders-api-openapi.yml
- filename: smtp2go-dedicated-ips-api-openapi.yml
  format: yaml
  label: SMTP2GO DEDICATED IPS API
  slug: smtp2go-dedicated-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-dedicated-ips-api-openapi.yml
- filename: smtp2go-email-archive-api-openapi.yml
  format: yaml
  label: SMTP2GO EMAIL ARCHIVE API
  slug: smtp2go-email-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-email-archive-api-openapi.yml
- filename: smtp2go-emails-api-openapi.yml
  format: yaml
  label: SMTP2GO EMAILS API
  slug: smtp2go-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-emails-api-openapi.yml
- filename: smtp2go-ip-auth-api-openapi.yml
  format: yaml
  label: SMTP2GO IP AUTH API
  slug: smtp2go-ip-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-ip-auth-api-openapi.yml
- filename: smtp2go-sender-domains-api-openapi.yml
  format: yaml
  label: SMTP2GO SENDER DOMAINS API
  slug: smtp2go-sender-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-sender-domains-api-openapi.yml
- filename: smtp2go-single-sender-emails-api-openapi.yml
  format: yaml
  label: SMTP2GO SINGLE SENDER EMAILS API
  slug: smtp2go-single-sender-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-single-sender-emails-api-openapi.yml
- filename: smtp2go-statistics-api-openapi.yml
  format: yaml
  label: SMTP2GO STATISTICS API
  slug: smtp2go-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-statistics-api-openapi.yml
- filename: smtp2go-ip-allowlist-api-openapi.yml
  format: yaml
  label: SMTP2GO IP Allowlist API
  slug: smtp2go-ip-allowlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smtp2go/openapi/smtp2go-ip-allowlist-api-openapi.yml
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
  domain: smtp2go.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 22:19:54 2027 GMT
  host: www.smtp2go.com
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
- cert_expires: Mar  2 15:38:55 2027 GMT
  host: developers.smtp2go.com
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
- cert_expires: Jun 17 23:59:59 2027 GMT
  host: api.smtp2go.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SMTP2GO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMTP2GO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SMTP2GO
provider_slug: smtp2go
slug: smtp2go-domain-security
source_filename: smtp2go-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smtp2go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:19:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.smtp2go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:38:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smtp2go.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smtp2go.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smtp2go/security/smtp2go-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email
- Email Delivery
- Transactional Email
- SMTP
- SMS
- Email API
- Deliverability
- Webhook
- Messaging
- Communications
- MCP
- Agent Skills
---
