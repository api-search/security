---
api_specs:
- filename: simbox-app-account-api-openapi.yml
  format: yaml
  label: SimBox Account API
  slug: simbox-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-account-api-openapi.yml
- filename: simbox-app-blacklist-api-openapi.yml
  format: yaml
  label: SimBox Blacklist API
  slug: simbox-app-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-blacklist-api-openapi.yml
- filename: simbox-app-campaigns-api-openapi.yml
  format: yaml
  label: SimBox Campaigns API
  slug: simbox-app-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-campaigns-api-openapi.yml
- filename: simbox-app-contacts-api-openapi.yml
  format: yaml
  label: SimBox Contacts API
  slug: simbox-app-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-contacts-api-openapi.yml
- filename: simbox-app-devices-api-openapi.yml
  format: yaml
  label: SimBox Devices API
  slug: simbox-app-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-devices-api-openapi.yml
- filename: simbox-app-events-api-openapi.yml
  format: yaml
  label: SimBox Events API
  slug: simbox-app-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-events-api-openapi.yml
- filename: simbox-app-messages-api-openapi.yml
  format: yaml
  label: SimBox Messages API
  slug: simbox-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-messages-api-openapi.yml
- filename: simbox-app-meta-api-openapi.yml
  format: yaml
  label: SimBox Meta API
  slug: simbox-app-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-meta-api-openapi.yml
- filename: simbox-app-templates-api-openapi.yml
  format: yaml
  label: SimBox Templates API
  slug: simbox-app-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-templates-api-openapi.yml
- filename: simbox-app-ussd-api-openapi.yml
  format: yaml
  label: SimBox USSD API
  slug: simbox-app-ussd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-ussd-api-openapi.yml
- filename: simbox-app-webhooks-api-openapi.yml
  format: yaml
  label: SimBox Webhooks API
  slug: simbox-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simbox-app/openapi/simbox-app-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simbox.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:26:20 2027 GMT
  host: simbox.app
  hsts: true
  hsts_max_age: 63072000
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
name: SimBox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimBox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SimBox
provider_slug: simbox-app
slug: simbox-app-domain-security
source_filename: simbox-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simbox.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:26:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: simbox.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simbox-app/security/simbox-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SMS
- Android
- Gateways
- Messaging
---
