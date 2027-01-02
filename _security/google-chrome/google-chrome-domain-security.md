---
api_specs:
- filename: google-chrome-challenge-api-openapi.yml
  format: yaml
  label: Google Chrome Challenge API
  slug: google-chrome-challenge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-challenge-api-openapi.yml
- filename: google-chrome-operations-api-openapi.yml
  format: yaml
  label: Google Chrome Operations API
  slug: google-chrome-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-operations-api-openapi.yml
- filename: google-chrome-platforms-api-openapi.yml
  format: yaml
  label: Google Chrome Platforms API
  slug: google-chrome-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-platforms-api-openapi.yml
- filename: google-chrome-publishers-api-openapi.yml
  format: yaml
  label: Google Chrome Publishers API
  slug: google-chrome-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-publishers-api-openapi.yml
- filename: google-chrome-records-api-openapi.yml
  format: yaml
  label: Google Chrome Records API
  slug: google-chrome-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-records-api-openapi.yml
- filename: google-chrome-app-details-api-openapi.yml
  format: yaml
  label: Google Chrome App Details API
  slug: google-chrome-app-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-app-details-api-openapi.yml
- filename: google-chrome-reports-api-openapi.yml
  format: yaml
  label: Google Chrome Reports API
  slug: google-chrome-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-reports-api-openapi.yml
- filename: google-chrome-telemetry-devices-api-openapi.yml
  format: yaml
  label: Google Chrome Telemetry Devices API
  slug: google-chrome-telemetry-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-telemetry-devices-api-openapi.yml
- filename: google-chrome-telemetry-events-api-openapi.yml
  format: yaml
  label: Google Chrome Telemetry Events API
  slug: google-chrome-telemetry-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-telemetry-events-api-openapi.yml
- filename: google-chrome-telemetry-notification-configs-api-openapi.yml
  format: yaml
  label: Google Chrome Telemetry Notification Configs API
  slug: google-chrome-telemetry-notification-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-telemetry-notification-configs-api-openapi.yml
- filename: google-chrome-telemetry-users-api-openapi.yml
  format: yaml
  label: Google Chrome Telemetry Users API
  slug: google-chrome-telemetry-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-telemetry-users-api-openapi.yml
- filename: google-chrome-customers-api-openapi.yml
  format: yaml
  label: Google Chrome Customers API
  slug: google-chrome-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-customers-api-openapi.yml
- filename: google-chrome-media-api-openapi.yml
  format: yaml
  label: Google Chrome Media API
  slug: google-chrome-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-chrome/openapi/google-chrome-media-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: google.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chromeenterprise.google
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 08:34:08 2027 GMT
  host: google.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:52 2027 GMT
  host: chromeenterprise.google
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:36:04 2027 GMT
  host: verifiedaccess.googleapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Chrome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Chrome, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Chrome
provider_slug: google-chrome
slug: google-chrome-domain-security
source_filename: google-chrome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: google.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:08 2027 GMT\n  hsts: false\n- host: chromeenterprise.google\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:52 2027 GMT\n  hsts: false\n- host: verifiedaccess.googleapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:36:04 2027 GMT\n  hsts: null\ndomains:\n- domain: google.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: chromeenterprise.google\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-chrome/security/google-chrome-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Browser
- Chrome Extensions
- Developer Tools
- Web Platform
- Document Editing
- Collaboration
- Cloud Storage
- Productivity
---
