---
api_specs:
- filename: appium-actions-api-openapi.yml
  format: yaml
  label: Appium Actions API
  slug: appium-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-actions-api-openapi.yml
- filename: appium-alerts-api-openapi.yml
  format: yaml
  label: Appium Alerts API
  slug: appium-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-alerts-api-openapi.yml
- filename: appium-appium-device-api-openapi.yml
  format: yaml
  label: Appium Device API
  slug: appium-appium-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-appium-device-api-openapi.yml
- filename: appium-appium-session-api-openapi.yml
  format: yaml
  label: Appium Session API
  slug: appium-appium-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-appium-session-api-openapi.yml
- filename: appium-cookies-api-openapi.yml
  format: yaml
  label: Appium Cookies API
  slug: appium-cookies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-cookies-api-openapi.yml
- filename: appium-elements-api-openapi.yml
  format: yaml
  label: Appium Elements API
  slug: appium-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-elements-api-openapi.yml
- filename: appium-navigation-api-openapi.yml
  format: yaml
  label: Appium Navigation API
  slug: appium-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-navigation-api-openapi.yml
- filename: appium-screenshots-api-openapi.yml
  format: yaml
  label: Appium Screenshots API
  slug: appium-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-screenshots-api-openapi.yml
- filename: appium-server-api-openapi.yml
  format: yaml
  label: Appium Server API
  slug: appium-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-server-api-openapi.yml
- filename: appium-sessions-api-openapi.yml
  format: yaml
  label: Appium Sessions API
  slug: appium-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appium/openapi/appium-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 19:12:36 2027 GMT
  host: appium.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Appium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Appium
provider_slug: appium
slug: appium-domain-security
source_filename: appium-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appium.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 19:12:36 2027 GMT\n  hsts: false\ndomains:\n- domain: appium.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appium/security/appium-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Appium
- Android
- Cross-Platform
- iOS
- Mobile Testing
- Open Source
- OpenJS Foundation
- Test Automation
- WebDriver
- Testing
---
