---
api_specs:
- filename: huddlekit-account-api-openapi.yml
  format: yaml
  label: Huddlekit Account API
  slug: huddlekit-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-account-api-openapi.yml
- filename: huddlekit-comments-api-openapi.yml
  format: yaml
  label: Huddlekit Comments API
  slug: huddlekit-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-comments-api-openapi.yml
- filename: huddlekit-events-api-openapi.yml
  format: yaml
  label: Huddlekit Events API
  slug: huddlekit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-events-api-openapi.yml
- filename: huddlekit-projects-api-openapi.yml
  format: yaml
  label: Huddlekit Projects API
  slug: huddlekit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-projects-api-openapi.yml
- filename: huddlekit-webhook-events-api-openapi.yml
  format: yaml
  label: Huddlekit Webhook events API
  slug: huddlekit-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-webhook-events-api-openapi.yml
- filename: huddlekit-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Huddlekit Webhook subscriptions API
  slug: huddlekit-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huddlekit/openapi/huddlekit-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: huddlekit.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 20:11:08 2027 GMT
  host: huddlekit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:24:49 2027 GMT
  host: app.huddlekit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Huddlekit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Huddlekit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Huddlekit
provider_slug: huddlekit
slug: huddlekit-domain-security
source_filename: huddlekit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: huddlekit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:11:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.huddlekit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:24:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: huddlekit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/huddlekit/security/huddlekit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Visual Annotation
- Website Feedback
- Developer Tools
- AI Integration
---
