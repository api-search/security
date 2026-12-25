---
api_specs:
- filename: mxgate-io-account-api-openapi.yml
  format: yaml
  label: mxgate Account API
  slug: mxgate-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-account-api-openapi.yml
- filename: mxgate-io-aliases-api-openapi.yml
  format: yaml
  label: mxgate Aliases API
  slug: mxgate-io-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-aliases-api-openapi.yml
- filename: mxgate-io-billing-api-openapi.yml
  format: yaml
  label: mxgate Billing API
  slug: mxgate-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-billing-api-openapi.yml
- filename: mxgate-io-connected-apps-api-openapi.yml
  format: yaml
  label: mxgate Connected apps API
  slug: mxgate-io-connected-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-connected-apps-api-openapi.yml
- filename: mxgate-io-destinations-api-openapi.yml
  format: yaml
  label: mxgate Destinations API
  slug: mxgate-io-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-destinations-api-openapi.yml
- filename: mxgate-io-domains-api-openapi.yml
  format: yaml
  label: mxgate Domains API
  slug: mxgate-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-domains-api-openapi.yml
- filename: mxgate-io-keys-api-openapi.yml
  format: yaml
  label: mxgate Keys API
  slug: mxgate-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-keys-api-openapi.yml
- filename: mxgate-io-logs-api-openapi.yml
  format: yaml
  label: mxgate Logs API
  slug: mxgate-io-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-logs-api-openapi.yml
- filename: mxgate-io-notifications-api-openapi.yml
  format: yaml
  label: mxgate Notifications API
  slug: mxgate-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-notifications-api-openapi.yml
- filename: mxgate-io-send-api-openapi.yml
  format: yaml
  label: mxgate Send API
  slug: mxgate-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-api-openapi.yml
- filename: mxgate-io-send-as-api-openapi.yml
  format: yaml
  label: mxgate Send As API
  slug: mxgate-io-send-as-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-send-as-api-openapi.yml
- filename: mxgate-io-sign-in-api-openapi.yml
  format: yaml
  label: mxgate Sign In API
  slug: mxgate-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-sign-in-api-openapi.yml
- filename: mxgate-io-status-api-openapi.yml
  format: yaml
  label: mxgate Status API
  slug: mxgate-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mxgate-io/openapi/mxgate-io-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mxgate.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 00:59:53 2027 GMT
  host: mxgate.io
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
name: mxgate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mxgate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: mxgate
provider_slug: mxgate-io
slug: mxgate-io-domain-security
source_filename: mxgate-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mxgate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 00:59:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mxgate.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mxgate-io/security/mxgate-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email
- Email Forwarding
- DNS
- Transactional Email
- MCP
- AI Agents
- Developer Tools
---
