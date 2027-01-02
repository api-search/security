---
api_specs:
- filename: opsgenie-account-api-openapi.yml
  format: yaml
  label: OpsGenie Account API
  slug: opsgenie-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-account-api-openapi.yml
- filename: opsgenie-alerts-api-openapi.yml
  format: yaml
  label: OpsGenie Alerts API
  slug: opsgenie-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-alerts-api-openapi.yml
- filename: opsgenie-escalations-api-openapi.yml
  format: yaml
  label: OpsGenie Escalations API
  slug: opsgenie-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-escalations-api-openapi.yml
- filename: opsgenie-heartbeats-api-openapi.yml
  format: yaml
  label: OpsGenie Heartbeats API
  slug: opsgenie-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-heartbeats-api-openapi.yml
- filename: opsgenie-incidents-api-openapi.yml
  format: yaml
  label: OpsGenie Incidents API
  slug: opsgenie-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-incidents-api-openapi.yml
- filename: opsgenie-integrations-api-openapi.yml
  format: yaml
  label: OpsGenie Integrations API
  slug: opsgenie-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-integrations-api-openapi.yml
- filename: opsgenie-maintenance-api-openapi.yml
  format: yaml
  label: OpsGenie Maintenance API
  slug: opsgenie-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-maintenance-api-openapi.yml
- filename: opsgenie-notification-rules-api-openapi.yml
  format: yaml
  label: OpsGenie Notification Rules API
  slug: opsgenie-notification-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-notification-rules-api-openapi.yml
- filename: opsgenie-on-call-api-openapi.yml
  format: yaml
  label: OpsGenie On-Call API
  slug: opsgenie-on-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-on-call-api-openapi.yml
- filename: opsgenie-overrides-api-openapi.yml
  format: yaml
  label: OpsGenie Overrides API
  slug: opsgenie-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-overrides-api-openapi.yml
- filename: opsgenie-rotations-api-openapi.yml
  format: yaml
  label: OpsGenie Rotations API
  slug: opsgenie-rotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-rotations-api-openapi.yml
- filename: opsgenie-schedules-api-openapi.yml
  format: yaml
  label: OpsGenie Schedules API
  slug: opsgenie-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-schedules-api-openapi.yml
- filename: opsgenie-services-api-openapi.yml
  format: yaml
  label: OpsGenie Services API
  slug: opsgenie-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-services-api-openapi.yml
- filename: opsgenie-teams-api-openapi.yml
  format: yaml
  label: OpsGenie Teams API
  slug: opsgenie-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-teams-api-openapi.yml
- filename: opsgenie-users-api-openapi.yml
  format: yaml
  label: OpsGenie Users API
  slug: opsgenie-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opsgenie/openapi/opsgenie-users-api-openapi.yml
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
  domain: opsgenie.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
  - zoom
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: atlassian.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Jun 26 22:25:27 2027 GMT
  host: docs.opsgenie.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.atlassian.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 30 07:26:37 2027 GMT
  host: api.opsgenie.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpsGenie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpsGenie, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpsGenie
provider_slug: opsgenie
slug: opsgenie-domain-security
source_filename: opsgenie-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.opsgenie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 22:25:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.atlassian.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.opsgenie.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 07:26:37 2027 GMT\n  hsts: null\ndomains:\n- domain: opsgenie.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: atlassian.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com; account=c2eb0f50ca113d7543d58a10f523d0469ff922f115e5e4e9056f3d5f87d3356c\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  - twilio\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opsgenie/security/opsgenie-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Alerts
- Incident Management
- Monitoring
- On-Call
- Incident Response
---
