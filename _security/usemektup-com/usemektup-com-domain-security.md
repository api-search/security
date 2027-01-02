---
api_specs:
- filename: usemektup-com-account-api-openapi.yml
  format: yaml
  label: Mektup Account API
  slug: usemektup-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-account-api-openapi.yml
- filename: usemektup-com-billing-api-openapi.yml
  format: yaml
  label: Mektup Billing API
  slug: usemektup-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-billing-api-openapi.yml
- filename: usemektup-com-contacts-api-openapi.yml
  format: yaml
  label: Mektup Contacts API
  slug: usemektup-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-contacts-api-openapi.yml
- filename: usemektup-com-domains-api-openapi.yml
  format: yaml
  label: Mektup Domains API
  slug: usemektup-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-domains-api-openapi.yml
- filename: usemektup-com-drafts-api-openapi.yml
  format: yaml
  label: Mektup Drafts API
  slug: usemektup-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-drafts-api-openapi.yml
- filename: usemektup-com-folders-api-openapi.yml
  format: yaml
  label: Mektup Folders API
  slug: usemektup-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-folders-api-openapi.yml
- filename: usemektup-com-forwarding-api-openapi.yml
  format: yaml
  label: Mektup Forwarding API
  slug: usemektup-com-forwarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-forwarding-api-openapi.yml
- filename: usemektup-com-identity-api-openapi.yml
  format: yaml
  label: Mektup Identity API
  slug: usemektup-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-identity-api-openapi.yml
- filename: usemektup-com-mailboxes-api-openapi.yml
  format: yaml
  label: Mektup Mailboxes API
  slug: usemektup-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-mailboxes-api-openapi.yml
- filename: usemektup-com-messages-api-openapi.yml
  format: yaml
  label: Mektup Messages API
  slug: usemektup-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-messages-api-openapi.yml
- filename: usemektup-com-sending-api-openapi.yml
  format: yaml
  label: Mektup Sending API
  slug: usemektup-com-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-sending-api-openapi.yml
- filename: usemektup-com-vacation-api-openapi.yml
  format: yaml
  label: Mektup Vacation API
  slug: usemektup-com-vacation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-vacation-api-openapi.yml
- filename: usemektup-com-webhooks-api-openapi.yml
  format: yaml
  label: Mektup Webhooks API
  slug: usemektup-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-webhooks-api-openapi.yml
- filename: usemektup-com-api-keys-api-openapi.yml
  format: yaml
  label: Mektup API Keys API
  slug: usemektup-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-api-keys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: usemektup.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 12:34:40 2027 GMT
  host: usemektup.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 10:24:41 2027 GMT
  host: api.usemektup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mektup Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mektup, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Mektup
provider_slug: usemektup-com
slug: usemektup-com-domain-security
source_filename: usemektup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usemektup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:34:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.usemektup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:24:41 2027 GMT\n  hsts: null\ndomains:\n- domain: usemektup.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usemektup-com/security/usemektup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- AI Agents
- Software-as-a-Service
- Programmable
---
