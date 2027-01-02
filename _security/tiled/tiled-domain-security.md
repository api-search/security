---
api_specs:
- filename: tiled-analytics-api-openapi.yml
  format: yaml
  label: Tiled Analytics API
  slug: tiled-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-analytics-api-openapi.yml
- filename: tiled-embed-api-openapi.yml
  format: yaml
  label: Tiled Embed API
  slug: tiled-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-embed-api-openapi.yml
- filename: tiled-microapps-api-openapi.yml
  format: yaml
  label: Tiled Microapps API
  slug: tiled-microapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-microapps-api-openapi.yml
- filename: tiled-personalization-api-openapi.yml
  format: yaml
  label: Tiled Personalization API
  slug: tiled-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-personalization-api-openapi.yml
- filename: tiled-sharedmicroapps-api-openapi.yml
  format: yaml
  label: Tiled Sharedmicroapps API
  slug: tiled-sharedmicroapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-sharedmicroapps-api-openapi.yml
- filename: tiled-universal-link-api-openapi.yml
  format: yaml
  label: Tiled universal link API
  slug: tiled-universal-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-universal-link-api-openapi.yml
- filename: tiled-users-api-openapi.yml
  format: yaml
  label: Tiled Users API
  slug: tiled-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tiled.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 28 18:27:04 2027 GMT
  host: tiled.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tiled Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tiled, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tiled
provider_slug: tiled
slug: tiled-domain-security
source_filename: tiled-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tiled.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:27:04 2027 GMT\n  hsts: false\ndomains:\n- domain: tiled.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tiled/security/tiled-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- No-Code
- Interactive Content
- Micro Apps
- Sales Enablement
- Marketing
- Content Management
- Artificial Intelligence
---
