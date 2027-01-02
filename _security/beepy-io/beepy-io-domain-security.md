---
api_specs:
- filename: beepy-io-asks-api-openapi.yml
  format: yaml
  label: Beepy Asks API
  slug: beepy-io-asks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-asks-api-openapi.yml
- filename: beepy-io-channels-api-openapi.yml
  format: yaml
  label: Beepy Channels API
  slug: beepy-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-channels-api-openapi.yml
- filename: beepy-io-connect-api-openapi.yml
  format: yaml
  label: Beepy Connect API
  slug: beepy-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-connect-api-openapi.yml
- filename: beepy-io-key-api-openapi.yml
  format: yaml
  label: Beepy Key API
  slug: beepy-io-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-key-api-openapi.yml
- filename: beepy-io-posts-api-openapi.yml
  format: yaml
  label: Beepy Posts API
  slug: beepy-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-posts-api-openapi.yml
- filename: beepy-io-runs-api-openapi.yml
  format: yaml
  label: Beepy Runs API
  slug: beepy-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-runs-api-openapi.yml
- filename: beepy-io-sign-in-api-openapi.yml
  format: yaml
  label: Beepy Sign In API
  slug: beepy-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beepy-io/openapi/beepy-io-sign-in-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: beepy.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 12 13:56:21 2027 GMT
  host: beepy.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Beepy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beepy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Beepy
provider_slug: beepy-io
slug: beepy-io-domain-security
source_filename: beepy-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beepy.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 13:56:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: beepy.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beepy-io/security/beepy-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Notification
- Push Notifications
- Approvals
- Human-in-the-loop
- MCP
- Webhook
- Developer Tools
- AI Agents
- Mobile
---
