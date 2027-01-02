---
api_specs:
- filename: elaan-io-api-keys-api-openapi.yml
  format: yaml
  label: Elaan API Keys API
  slug: elaan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-api-keys-api-openapi.yml
- filename: elaan-io-auth-api-openapi.yml
  format: yaml
  label: Elaan Auth API
  slug: elaan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-auth-api-openapi.yml
- filename: elaan-io-billing-api-openapi.yml
  format: yaml
  label: Elaan Billing API
  slug: elaan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-billing-api-openapi.yml
- filename: elaan-io-brandings-api-openapi.yml
  format: yaml
  label: Elaan Brandings API
  slug: elaan-io-brandings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-brandings-api-openapi.yml
- filename: elaan-io-contacts-api-openapi.yml
  format: yaml
  label: Elaan Contacts API
  slug: elaan-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-contacts-api-openapi.yml
- filename: elaan-io-email-templates-api-openapi.yml
  format: yaml
  label: Elaan Email Templates API
  slug: elaan-io-email-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-templates-api-openapi.yml
- filename: elaan-io-email-transport-api-openapi.yml
  format: yaml
  label: Elaan Email Transport API
  slug: elaan-io-email-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-email-transport-api-openapi.yml
- filename: elaan-io-health-api-openapi.yml
  format: yaml
  label: Elaan Health API
  slug: elaan-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-health-api-openapi.yml
- filename: elaan-io-inbox-templates-api-openapi.yml
  format: yaml
  label: Elaan Inbox Templates API
  slug: elaan-io-inbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-inbox-templates-api-openapi.yml
- filename: elaan-io-meta-api-openapi.yml
  format: yaml
  label: Elaan Meta API
  slug: elaan-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-meta-api-openapi.yml
- filename: elaan-io-notification-types-api-openapi.yml
  format: yaml
  label: Elaan Notification Types API
  slug: elaan-io-notification-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notification-types-api-openapi.yml
- filename: elaan-io-notifications-api-openapi.yml
  format: yaml
  label: Elaan Notifications API
  slug: elaan-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-notifications-api-openapi.yml
- filename: elaan-io-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Push Templates API
  slug: elaan-io-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-templates-api-openapi.yml
- filename: elaan-io-push-transport-api-openapi.yml
  format: yaml
  label: Elaan Push Transport API
  slug: elaan-io-push-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-push-transport-api-openapi.yml
- filename: elaan-io-sender-domains-api-openapi.yml
  format: yaml
  label: Elaan Sender Domains API
  slug: elaan-io-sender-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-sender-domains-api-openapi.yml
- filename: elaan-io-web-push-api-openapi.yml
  format: yaml
  label: Elaan Web Push API
  slug: elaan-io-web-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-api-openapi.yml
- filename: elaan-io-web-push-templates-api-openapi.yml
  format: yaml
  label: Elaan Web Push Templates API
  slug: elaan-io-web-push-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-web-push-templates-api-openapi.yml
- filename: elaan-io-webhooks-api-openapi.yml
  format: yaml
  label: Elaan Webhooks API
  slug: elaan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elaan-io/openapi/elaan-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elaan.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  8 11:27:09 2027 GMT
  host: elaan.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elaan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elaan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elaan
provider_slug: elaan-io
slug: elaan-io-domain-security
source_filename: elaan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elaan.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  8 11:27:09 2027 GMT\n  hsts: false\ndomains:\n- domain: elaan.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elaan-io/security/elaan-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Notification
- In-App Inbox
- Email
- Push Notifications
- Messaging
- Real-Time
- Server-Sent Events
- Multi-Tenant
- Self-Hosted
- MCP
---
