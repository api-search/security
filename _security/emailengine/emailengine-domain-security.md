---
api_specs:
- filename: emailengine-account-api-openapi.yml
  format: yaml
  label: EmailEngine Account API
  slug: emailengine-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-account-api-openapi.yml
- filename: emailengine-accounts-api-openapi.yml
  format: yaml
  label: EmailEngine Accounts API
  slug: emailengine-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-accounts-api-openapi.yml
- filename: emailengine-autoconfig-api-openapi.yml
  format: yaml
  label: EmailEngine Autoconfig API
  slug: emailengine-autoconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-autoconfig-api-openapi.yml
- filename: emailengine-deliverytest-api-openapi.yml
  format: yaml
  label: EmailEngine Deliverytest API
  slug: emailengine-deliverytest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-deliverytest-api-openapi.yml
- filename: emailengine-gateways-api-openapi.yml
  format: yaml
  label: EmailEngine Gateways API
  slug: emailengine-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-gateways-api-openapi.yml
- filename: emailengine-license-api-openapi.yml
  format: yaml
  label: EmailEngine License API
  slug: emailengine-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-license-api-openapi.yml
- filename: emailengine-logs-api-openapi.yml
  format: yaml
  label: EmailEngine Logs API
  slug: emailengine-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-logs-api-openapi.yml
- filename: emailengine-outbox-api-openapi.yml
  format: yaml
  label: EmailEngine Outbox API
  slug: emailengine-outbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-outbox-api-openapi.yml
- filename: emailengine-stats-api-openapi.yml
  format: yaml
  label: EmailEngine Stats API
  slug: emailengine-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-stats-api-openapi.yml
- filename: emailengine-templates-api-openapi.yml
  format: yaml
  label: EmailEngine Templates API
  slug: emailengine-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-templates-api-openapi.yml
- filename: emailengine-tokens-api-openapi.yml
  format: yaml
  label: EmailEngine Tokens API
  slug: emailengine-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-tokens-api-openapi.yml
- filename: emailengine-webhookroutes-api-openapi.yml
  format: yaml
  label: EmailEngine Webhookroutes API
  slug: emailengine-webhookroutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-webhookroutes-api-openapi.yml
- filename: emailengine-oauth2-api-openapi.yml
  format: yaml
  label: EmailEngine Oauth2 API
  slug: emailengine-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emailengine/openapi/emailengine-oauth2-api-openapi.yml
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
  domain: emailengine.app
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 05:17:41 2027 GMT
  host: www.emailengine.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 05:17:41 2027 GMT
  host: emailengine.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 00:59:50 2027 GMT
  host: api.emailengine.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EmailEngine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EmailEngine, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EmailEngine
provider_slug: emailengine
slug: emailengine-domain-security
source_filename: emailengine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emailengine.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:17:41 2027 GMT\n  hsts: false\n- host: emailengine.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:17:41 2027 GMT\n  hsts: false\n- host: api.emailengine.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 00:59:50 2027 GMT\n  hsts: false\ndomains:\n- domain: emailengine.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emailengine/security/emailengine-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Email API
- IMAP
- SMTP
- Webhook
---
