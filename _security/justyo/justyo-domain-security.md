---
api_specs:
- filename: justyo-account-api-openapi.yml
  format: yaml
  label: justyo Account API
  slug: justyo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justyo/openapi/justyo-account-api-openapi.yml
- filename: justyo-yo-api-openapi.yml
  format: yaml
  label: justyo Yo API
  slug: justyo-yo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justyo/openapi/justyo-yo-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: justyo.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 08:56:03 2027 GMT
  host: justyo.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.justyo.co
  https: false
  https_record:
    present: false
- host: api.justyo.co
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: justyo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for justyo, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: justyo
provider_slug: justyo
slug: justyo-domain-security
source_filename: justyo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justyo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:56:03 2027 GMT\n  hsts: false\n- host: docs.justyo.co\n  https_record:\n    present: false\n  https: false\n- host: api.justyo.co\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: justyo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justyo/security/justyo-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Notification
- Push Notifications
- Messaging
- Mobile
- Developer Tools
- Defunct
---
