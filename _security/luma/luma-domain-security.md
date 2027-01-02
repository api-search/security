---
api_specs:
- filename: luma-calendars-api-openapi.yml
  format: yaml
  label: Luma Calendars API
  slug: luma-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-calendars-api-openapi.yml
- filename: luma-events-api-openapi.yml
  format: yaml
  label: Luma Events API
  slug: luma-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-events-api-openapi.yml
- filename: luma-memberships-api-openapi.yml
  format: yaml
  label: Luma Memberships API
  slug: luma-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-memberships-api-openapi.yml
- filename: luma-miscellaneous-api-openapi.yml
  format: yaml
  label: Luma Miscellaneous API
  slug: luma-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-miscellaneous-api-openapi.yml
- filename: luma-organizations-api-openapi.yml
  format: yaml
  label: Luma Organizations API
  slug: luma-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-organizations-api-openapi.yml
- filename: luma-webhooks-api-openapi.yml
  format: yaml
  label: Luma Webhooks API
  slug: luma-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-webhooks-api-openapi.yml
- filename: luma-webhook-types-api-openapi.yml
  format: yaml
  label: Luma Webhook Types API
  slug: luma-webhook-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/luma/openapi/luma-webhook-types-api-openapi.yml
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
  domain: luma.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 30 18:59:26 2027 GMT
  host: www.luma.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 06:27:30 2027 GMT
  host: docs.luma.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 30 18:59:26 2027 GMT
  host: public-api.luma.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Luma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Luma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Luma
provider_slug: luma
slug: luma-domain-security
source_filename: luma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.luma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.luma.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:27:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: public-api.luma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:59:26 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: luma.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/luma/security/luma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Event
- Event Management
- Ticketing
- Community
- Calendar
- Guests
- Attendance
---
