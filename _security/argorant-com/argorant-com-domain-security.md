---
api_specs:
- filename: argorant-com-account-api-openapi.yml
  format: yaml
  label: Argorant Account API
  slug: argorant-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-account-api-openapi.yml
- filename: argorant-com-blocklist-api-openapi.yml
  format: yaml
  label: Argorant Blocklist API
  slug: argorant-com-blocklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-blocklist-api-openapi.yml
- filename: argorant-com-campaigns-api-openapi.yml
  format: yaml
  label: Argorant Campaigns API
  slug: argorant-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-campaigns-api-openapi.yml
- filename: argorant-com-companies-api-openapi.yml
  format: yaml
  label: Argorant Companies API
  slug: argorant-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-companies-api-openapi.yml
- filename: argorant-com-credits-api-openapi.yml
  format: yaml
  label: Argorant Credits API
  slug: argorant-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-credits-api-openapi.yml
- filename: argorant-com-email-finder-api-openapi.yml
  format: yaml
  label: Argorant Email finder API
  slug: argorant-com-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-email-finder-api-openapi.yml
- filename: argorant-com-enrich-api-openapi.yml
  format: yaml
  label: Argorant Enrich API
  slug: argorant-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-enrich-api-openapi.yml
- filename: argorant-com-exports-api-openapi.yml
  format: yaml
  label: Argorant Exports API
  slug: argorant-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-exports-api-openapi.yml
- filename: argorant-com-inbox-api-openapi.yml
  format: yaml
  label: Argorant Inbox API
  slug: argorant-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-inbox-api-openapi.yml
- filename: argorant-com-integrations-api-openapi.yml
  format: yaml
  label: Argorant Integrations API
  slug: argorant-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-integrations-api-openapi.yml
- filename: argorant-com-lists-api-openapi.yml
  format: yaml
  label: Argorant Lists API
  slug: argorant-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-lists-api-openapi.yml
- filename: argorant-com-lookups-api-openapi.yml
  format: yaml
  label: Argorant Lookups API
  slug: argorant-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-lookups-api-openapi.yml
- filename: argorant-com-mailboxes-api-openapi.yml
  format: yaml
  label: Argorant Mailboxes API
  slug: argorant-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-mailboxes-api-openapi.yml
- filename: argorant-com-people-api-openapi.yml
  format: yaml
  label: Argorant People API
  slug: argorant-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-people-api-openapi.yml
- filename: argorant-com-verification-api-openapi.yml
  format: yaml
  label: Argorant Verification API
  slug: argorant-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-verification-api-openapi.yml
- filename: argorant-com-webhooks-api-openapi.yml
  format: yaml
  label: Argorant Webhooks API
  slug: argorant-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argorant-com/openapi/argorant-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: argorant.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 00:57:37 2027 GMT
  host: argorant.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 21:47:38 2027 GMT
  host: docs.argorant.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 12:37:37 2027 GMT
  host: app.argorant.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Argorant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argorant, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Argorant
provider_slug: argorant-com
slug: argorant-com-domain-security
source_filename: argorant-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argorant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:57:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.argorant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:47:38 2027 GMT\n  hsts: false\n- host: app.argorant.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 12:37:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: argorant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argorant-com/security/argorant-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Data
- Email Verification
- Artificial Intelligence
- Outreach
- Software-as-a-Service
---
