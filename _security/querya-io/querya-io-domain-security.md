---
api_specs:
- filename: querya-io-admin-api-openapi.yml
  format: yaml
  label: Querya Admin API
  slug: querya-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-admin-api-openapi.yml
- filename: querya-io-agent-api-openapi.yml
  format: yaml
  label: Querya Agent API
  slug: querya-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-agent-api-openapi.yml
- filename: querya-io-automation-api-openapi.yml
  format: yaml
  label: Querya Automation API
  slug: querya-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-automation-api-openapi.yml
- filename: querya-io-billing-api-openapi.yml
  format: yaml
  label: Querya Billing API
  slug: querya-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-billing-api-openapi.yml
- filename: querya-io-changelog-api-openapi.yml
  format: yaml
  label: Querya Changelog API
  slug: querya-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-changelog-api-openapi.yml
- filename: querya-io-connect-api-openapi.yml
  format: yaml
  label: Querya Connect API
  slug: querya-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connect-api-openapi.yml
- filename: querya-io-connectors-api-openapi.yml
  format: yaml
  label: Querya Connectors API
  slug: querya-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connectors-api-openapi.yml
- filename: querya-io-health-api-openapi.yml
  format: yaml
  label: Querya Health API
  slug: querya-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-health-api-openapi.yml
- filename: querya-io-invites-api-openapi.yml
  format: yaml
  label: Querya Invites API
  slug: querya-io-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-invites-api-openapi.yml
- filename: querya-io-notifications-api-openapi.yml
  format: yaml
  label: Querya Notifications API
  slug: querya-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-notifications-api-openapi.yml
- filename: querya-io-onboarding-api-openapi.yml
  format: yaml
  label: Querya Onboarding API
  slug: querya-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-onboarding-api-openapi.yml
- filename: querya-io-panel-api-openapi.yml
  format: yaml
  label: Querya Panel API
  slug: querya-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-panel-api-openapi.yml
- filename: querya-io-site-api-openapi.yml
  format: yaml
  label: Querya Site API
  slug: querya-io-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-site-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: querya.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 13:38:28 2027 GMT
  host: querya.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Querya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Querya, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Querya
provider_slug: querya-io
slug: querya-io-domain-security
source_filename: querya-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: querya.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:38:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: querya.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/querya-io/security/querya-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Google Ads
- Advertising
- Model Context Protocol
- AI Assistants
- Marketing
- WhatsApp
---
