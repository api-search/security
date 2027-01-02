---
api_specs:
- filename: playnance-agents-api-openapi.yml
  format: yaml
  label: Playnance Agents API
  slug: playnance-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-agents-api-openapi.yml
- filename: playnance-ai-api-openapi.yml
  format: yaml
  label: Playnance AI API
  slug: playnance-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-ai-api-openapi.yml
- filename: playnance-app-catalog-items-api-openapi.yml
  format: yaml
  label: Playnance App Catalog Items API
  slug: playnance-app-catalog-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-catalog-items-api-openapi.yml
- filename: playnance-app-folders-api-openapi.yml
  format: yaml
  label: Playnance App Folders API
  slug: playnance-app-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-app-folders-api-openapi.yml
- filename: playnance-apps-api-openapi.yml
  format: yaml
  label: Playnance Apps API
  slug: playnance-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-api-openapi.yml
- filename: playnance-apps-trash-api-openapi.yml
  format: yaml
  label: Playnance Apps Trash API
  slug: playnance-apps-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-apps-trash-api-openapi.yml
- filename: playnance-billing-api-openapi.yml
  format: yaml
  label: Playnance Billing API
  slug: playnance-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-billing-api-openapi.yml
- filename: playnance-external-auth-api-openapi.yml
  format: yaml
  label: Playnance External Auth API
  slug: playnance-external-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-external-auth-api-openapi.yml
- filename: playnance-files-api-openapi.yml
  format: yaml
  label: Playnance Files API
  slug: playnance-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-files-api-openapi.yml
- filename: playnance-fonts-api-openapi.yml
  format: yaml
  label: Playnance Fonts API
  slug: playnance-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-fonts-api-openapi.yml
- filename: playnance-payment-webhooks-api-openapi.yml
  format: yaml
  label: Playnance Payment Webhooks API
  slug: playnance-payment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payment-webhooks-api-openapi.yml
- filename: playnance-payments-api-openapi.yml
  format: yaml
  label: Playnance Payments API
  slug: playnance-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-payments-api-openapi.yml
- filename: playnance-session-recordings-api-openapi.yml
  format: yaml
  label: Playnance Session Recordings API
  slug: playnance-session-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-session-recordings-api-openapi.yml
- filename: playnance-socket-sessions-api-openapi.yml
  format: yaml
  label: Playnance Socket Sessions API
  slug: playnance-socket-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-socket-sessions-api-openapi.yml
- filename: playnance-workspace-api-openapi.yml
  format: yaml
  label: Playnance Workspace API
  slug: playnance-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playnance/openapi/playnance-workspace-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: equityzen.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: playnance.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 17:27:40 2027 GMT
  host: playnance.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 13:14:31 2027 GMT
  host: app.base44.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Playnance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playnance, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Playnance
provider_slug: playnance
slug: playnance-domain-security
source_filename: playnance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: playnance.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 17:27:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.base44.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:14:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n- domain: playnance.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playnance/security/playnance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
