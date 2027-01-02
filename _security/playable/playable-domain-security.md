---
api_specs:
- filename: playable-campaigns-api-openapi.yml
  format: yaml
  label: Playable Campaigns API
  slug: playable-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playable/openapi/playable-campaigns-api-openapi.yml
- filename: playable-media-api-openapi.yml
  format: yaml
  label: Playable Media API
  slug: playable-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playable/openapi/playable-media-api-openapi.yml
- filename: playable-user-api-openapi.yml
  format: yaml
  label: Playable User API
  slug: playable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playable/openapi/playable-user-api-openapi.yml
- filename: playable-oauth-api-openapi.yml
  format: yaml
  label: Playable OAUTH API
  slug: playable-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/playable/openapi/playable-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:tech-services+caareport@playable.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: playable.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 18:26:15 2027 GMT
  host: playable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 08:25:39 2027 GMT
  host: sdk.playable.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 00:14:18 2027 GMT
  host: api.playable.com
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
name: Playable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Playable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Playable
provider_slug: playable
slug: playable-domain-security
source_filename: playable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: playable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:26:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sdk.playable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 08:25:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.playable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 00:14:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: playable.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:tech-services+caareport@playable.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/playable/security/playable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing Gamification
- Interactive Marketing
- Campaign Management
- Zero-Party Data
- Lead Generation
- Loyalty
- MarTech
- Webhook
- OAuth
- Authentication
---
