---
api_specs:
- filename: kard-attributions-api-openapi.yml
  format: yaml
  label: Kard Attributions API
  slug: kard-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-attributions-api-openapi.yml
- filename: kard-files-api-openapi.yml
  format: yaml
  label: Kard Files API
  slug: kard-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-files-api-openapi.yml
- filename: kard-notifications-notifications-api-openapi.yml
  format: yaml
  label: Kard notifications > Notifications API
  slug: kard-notifications-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-notifications-notifications-api-openapi.yml
- filename: kard-notifications-subscriptions-api-openapi.yml
  format: yaml
  label: Kard notifications > Subscriptions API
  slug: kard-notifications-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-notifications-subscriptions-api-openapi.yml
- filename: kard-organizations-api-openapi.yml
  format: yaml
  label: Kard Organizations API
  slug: kard-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-organizations-api-openapi.yml
- filename: kard-organizations-children-api-openapi.yml
  format: yaml
  label: Kard Organizations > Children API
  slug: kard-organizations-children-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-organizations-children-api-openapi.yml
- filename: kard-organizations-contentstrategies-api-openapi.yml
  format: yaml
  label: Kard Organizations > ContentStrategies API
  slug: kard-organizations-contentstrategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-organizations-contentstrategies-api-openapi.yml
- filename: kard-organizations-placements-api-openapi.yml
  format: yaml
  label: Kard Organizations > Placements API
  slug: kard-organizations-placements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-organizations-placements-api-openapi.yml
- filename: kard-ping-api-openapi.yml
  format: yaml
  label: Kard Ping API
  slug: kard-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-ping-api-openapi.yml
- filename: kard-rewards-api-openapi.yml
  format: yaml
  label: Kard Rewards API
  slug: kard-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-rewards-api-openapi.yml
- filename: kard-transactions-api-openapi.yml
  format: yaml
  label: Kard Transactions API
  slug: kard-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-transactions-api-openapi.yml
- filename: kard-users-api-openapi.yml
  format: yaml
  label: Kard Users API
  slug: kard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-users-api-openapi.yml
- filename: kard-users-attributions-api-openapi.yml
  format: yaml
  label: Kard users > attributions API
  slug: kard-users-attributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-users-attributions-api-openapi.yml
- filename: kard-users-rewards-api-openapi.yml
  format: yaml
  label: Kard users > Rewards API
  slug: kard-users-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-users-rewards-api-openapi.yml
- filename: kard-users-uploads-api-openapi.yml
  format: yaml
  label: Kard users > uploads API
  slug: kard-users-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-users-uploads-api-openapi.yml
- filename: kard-users-webview-api-openapi.yml
  format: yaml
  label: Kard users > WebView API
  slug: kard-users-webview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-users-webview-api-openapi.yml
- filename: kard-api-reference-api-openapi.yml
  format: yaml
  label: Kard API Reference API
  slug: kard-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kard/openapi/kard-api-reference-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getkard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - docusign
  - google
  - notion
hosts:
- cert_expires: Feb 18 02:55:30 2027 GMT
  host: getkard.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 15:15:25 2027 GMT
  host: docs.getkard.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun 25 14:22:58 2027 GMT
  host: rewards-api.getkard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kard
provider_slug: kard
slug: kard-domain-security
source_filename: kard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getkard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 02:55:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.getkard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:15:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: rewards-api.getkard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 14:22:58 2027 GMT\n  hsts: null\ndomains:\n- domain: getkard.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - docusign\n\
  \  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kard/security/kard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Rewards
- Card-Linked Offers
- Loyalty
- Fintech
- Commerce Media
- Advertising
- Transaction
- Cashback
- Webhook
- Loyalty & Incentives
---
