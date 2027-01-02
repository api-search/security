---
api_specs:
- filename: trustgate-live-bulk-jobs-api-openapi.yml
  format: yaml
  label: Trustgate Bulk jobs API
  slug: trustgate-live-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-bulk-jobs-api-openapi.yml
- filename: trustgate-live-checks-api-openapi.yml
  format: yaml
  label: Trustgate Checks API
  slug: trustgate-live-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-checks-api-openapi.yml
- filename: trustgate-live-devices-api-openapi.yml
  format: yaml
  label: Trustgate Devices API
  slug: trustgate-live-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-devices-api-openapi.yml
- filename: trustgate-live-feedback-api-openapi.yml
  format: yaml
  label: Trustgate Feedback API
  slug: trustgate-live-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-feedback-api-openapi.yml
- filename: trustgate-live-links-api-openapi.yml
  format: yaml
  label: Trustgate Links API
  slug: trustgate-live-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-links-api-openapi.yml
- filename: trustgate-live-rules-and-lists-api-openapi.yml
  format: yaml
  label: Trustgate Rules and lists API
  slug: trustgate-live-rules-and-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-rules-and-lists-api-openapi.yml
- filename: trustgate-live-tuning-api-openapi.yml
  format: yaml
  label: Trustgate Tuning API
  slug: trustgate-live-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-tuning-api-openapi.yml
- filename: trustgate-live-watchlist-api-openapi.yml
  format: yaml
  label: Trustgate Watchlist API
  slug: trustgate-live-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustgate-live/openapi/trustgate-live-watchlist-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: trustgate.live
  spf: true
hosts:
- cert_expires: Mar  2 08:25:58 2027 GMT
  host: trustgate.live
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trustgate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trustgate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Trustgate
provider_slug: trustgate-live
slug: trustgate-live-domain-security
source_filename: trustgate-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trustgate.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 08:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trustgate.live\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustgate-live/security/trustgate-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fraud Prevention
- Scoring
- Security
---
