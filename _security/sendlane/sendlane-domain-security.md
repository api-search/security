---
api_specs:
- filename: sendlane-automations-api-openapi.yml
  format: yaml
  label: Sendlane Automations API
  slug: sendlane-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-automations-api-openapi.yml
- filename: sendlane-campaigns-api-openapi.yml
  format: yaml
  label: Sendlane Campaigns API
  slug: sendlane-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-campaigns-api-openapi.yml
- filename: sendlane-contacts-api-openapi.yml
  format: yaml
  label: Sendlane Contacts API
  slug: sendlane-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-contacts-api-openapi.yml
- filename: sendlane-custom-fields-api-openapi.yml
  format: yaml
  label: Sendlane Custom Fields API
  slug: sendlane-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-fields-api-openapi.yml
- filename: sendlane-custom-integration-events-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integration Events API
  slug: sendlane-custom-integration-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integration-events-api-openapi.yml
- filename: sendlane-custom-integration-webhooks-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integration Webhooks API
  slug: sendlane-custom-integration-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integration-webhooks-api-openapi.yml
- filename: sendlane-custom-integrations-api-openapi.yml
  format: yaml
  label: Sendlane Custom Integrations API
  slug: sendlane-custom-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-custom-integrations-api-openapi.yml
- filename: sendlane-list-contacts-api-openapi.yml
  format: yaml
  label: Sendlane List Contacts API
  slug: sendlane-list-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-list-contacts-api-openapi.yml
- filename: sendlane-lists-api-openapi.yml
  format: yaml
  label: Sendlane Lists API
  slug: sendlane-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-lists-api-openapi.yml
- filename: sendlane-segments-api-openapi.yml
  format: yaml
  label: Sendlane Segments API
  slug: sendlane-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-segments-api-openapi.yml
- filename: sendlane-senders-api-openapi.yml
  format: yaml
  label: Sendlane Senders API
  slug: sendlane-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-senders-api-openapi.yml
- filename: sendlane-sms-api-openapi.yml
  format: yaml
  label: Sendlane SMS API
  slug: sendlane-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-sms-api-openapi.yml
- filename: sendlane-suppression-api-openapi.yml
  format: yaml
  label: Sendlane Suppression API
  slug: sendlane-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-suppression-api-openapi.yml
- filename: sendlane-tags-api-openapi.yml
  format: yaml
  label: Sendlane Tags API
  slug: sendlane-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendlane/openapi/sendlane-tags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sendlane.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  9 14:53:14 2027 GMT
  host: www.sendlane.com
  hsts: false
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
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: sendlane.stoplight.io
  hsts: null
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
- cert_expires: Jan 29 11:18:31 2027 GMT
  host: api.sendlane.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sendlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sendlane, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Sendlane
provider_slug: sendlane
slug: sendlane-domain-security
source_filename: sendlane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sendlane.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:53:14 2027 GMT\n  hsts: false\n- host: sendlane.stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\n- host: api.sendlane.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:18:31 2027 GMT\n  hsts: false\ndomains:\n- domain: sendlane.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sendlane/security/sendlane-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email Marketing
- SMS Marketing
- E-Commerce
- Marketing Automation
- Contacts
- Campaigns
- Segmentation
- Consent Management
- Suppression
- Event Tracking
- Revenue Attribution
---
