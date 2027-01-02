---
api_specs:
- filename: appsamurai-campaign-spend-api-openapi.yml
  format: yaml
  label: Appsamurai Campaign Spend API
  slug: appsamurai-campaign-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-campaign-spend-api-openapi.yml
- filename: appsamurai-app-api-openapi.yml
  format: yaml
  label: Appsamurai App API
  slug: appsamurai-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-app-api-openapi.yml
- filename: appsamurai-audience-api-openapi.yml
  format: yaml
  label: Appsamurai Audience API
  slug: appsamurai-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-audience-api-openapi.yml
- filename: appsamurai-instance-api-openapi.yml
  format: yaml
  label: Appsamurai Instance API
  slug: appsamurai-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-instance-api-openapi.yml
- filename: appsamurai-segment-api-openapi.yml
  format: yaml
  label: Appsamurai Segment API
  slug: appsamurai-segment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-segment-api-openapi.yml
- filename: appsamurai-story-api-openapi.yml
  format: yaml
  label: Appsamurai Story API
  slug: appsamurai-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-story-api-openapi.yml
- filename: appsamurai-story-group-api-openapi.yml
  format: yaml
  label: Appsamurai Story Group API
  slug: appsamurai-story-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsamurai/openapi/appsamurai-story-group-api-openapi.yml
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
  domain: appsamurai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 19:30:58 2027 GMT
  host: appsamurai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 03:42:04 2027 GMT
  host: help.appsamurai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: api.appsamurai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Appsamurai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appsamurai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Appsamurai
provider_slug: appsamurai
slug: appsamurai-domain-security
source_filename: appsamurai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appsamurai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:30:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.appsamurai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:42:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.appsamurai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: appsamurai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appsamurai/security/appsamurai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mobile
- Advertising
- User Acquisition
- Marketing
- App Growth
- Attribution
- Analytics
- Mobile Marketing
- SDK
- Storyly
- Content Experience
- In-App Stories
- MCP
- Mobile Commerce
---
