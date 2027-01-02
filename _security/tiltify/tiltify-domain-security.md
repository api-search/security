---
api_specs:
- filename: tiltify-auction-house-api-openapi.yml
  format: yaml
  label: Tiltify Auction House API
  slug: tiltify-auction-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-auction-house-api-openapi.yml
- filename: tiltify-donation-api-openapi.yml
  format: yaml
  label: Tiltify Donation API
  slug: tiltify-donation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-donation-api-openapi.yml
- filename: tiltify-legacy-relay-api-openapi.yml
  format: yaml
  label: Tiltify Legacy Relay API
  slug: tiltify-legacy-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-legacy-relay-api-openapi.yml
- filename: tiltify-personal-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Personal Campaign API
  slug: tiltify-personal-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-personal-campaign-api-openapi.yml
- filename: tiltify-webhook-api-openapi.yml
  format: yaml
  label: Tiltify Webhook API
  slug: tiltify-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-webhook-api-openapi.yml
- filename: tiltify-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Campaign API
  slug: tiltify-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-campaign-api-openapi.yml
- filename: tiltify-cause-api-openapi.yml
  format: yaml
  label: Tiltify Cause API
  slug: tiltify-cause-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-cause-api-openapi.yml
- filename: tiltify-fact-api-openapi.yml
  format: yaml
  label: Tiltify Fact API
  slug: tiltify-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fact-api-openapi.yml
- filename: tiltify-fundraising-event-api-openapi.yml
  format: yaml
  label: Tiltify Fundraising Event API
  slug: tiltify-fundraising-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fundraising-event-api-openapi.yml
- filename: tiltify-oauth-api-openapi.yml
  format: yaml
  label: Tiltify OAuth API
  slug: tiltify-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-oauth-api-openapi.yml
- filename: tiltify-team-api-openapi.yml
  format: yaml
  label: Tiltify Team API
  slug: tiltify-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-api-openapi.yml
- filename: tiltify-team-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Team Campaign API
  slug: tiltify-team-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-campaign-api-openapi.yml
- filename: tiltify-user-api-openapi.yml
  format: yaml
  label: Tiltify User API
  slug: tiltify-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiltify.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 10 12:33:46 2027 GMT
  host: tiltify.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiltify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiltify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tiltify
provider_slug: tiltify
slug: tiltify-domain-security
source_filename: tiltify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiltify.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tiltify.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiltify/security/tiltify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fundraising
- Charity
- Non-Profit
- Live Streaming
- Donations
- Webhook
- OAuth
---
