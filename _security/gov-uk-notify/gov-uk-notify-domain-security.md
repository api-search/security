---
api_specs:
- filename: gov-uk-notify-notifications-api-openapi.yml
  format: yaml
  label: GOV.UK Notify Notifications API
  slug: gov-uk-notify-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-notify/openapi/gov-uk-notify-notifications-api-openapi.yml
- filename: gov-uk-notify-received-text-messages-api-openapi.yml
  format: yaml
  label: GOV.UK Notify Received Text Messages API
  slug: gov-uk-notify-received-text-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-notify/openapi/gov-uk-notify-received-text-messages-api-openapi.yml
- filename: gov-uk-notify-templates-api-openapi.yml
  format: yaml
  label: GOV.UK Notify Templates API
  slug: gov-uk-notify-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gov-uk-notify/openapi/gov-uk-notify-templates-api-openapi.yml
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
  domain: service.gov.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 27 14:42:53 2027 GMT
  host: www.notifications.service.gov.uk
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
- cert_expires: Jun 27 00:56:51 2027 GMT
  host: docs.notifications.service.gov.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jun 27 14:42:53 2027 GMT
  host: api.notifications.service.gov.uk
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
name: GOV.UK Notify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GOV.UK Notify, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GOV.UK Notify
provider_slug: gov-uk-notify
slug: gov-uk-notify-domain-security
source_filename: gov-uk-notify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.notifications.service.gov.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 14:42:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.notifications.service.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 27 00:56:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.notifications.service.gov.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 14:42:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: service.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gov-uk-notify/security/gov-uk-notify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Notification
- Email
- SMS
- Text Messages
- Letters
- Government
- United Kingdom
- Public Sector
- GDS
- REST
---
