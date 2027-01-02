---
api_specs:
- filename: snapapi-pics-analyze-api-openapi.yml
  format: yaml
  label: SnapAPI Analyze API
  slug: snapapi-pics-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-analyze-api-openapi.yml
- filename: snapapi-pics-auth-api-openapi.yml
  format: yaml
  label: SnapAPI Auth API
  slug: snapapi-pics-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-auth-api-openapi.yml
- filename: snapapi-pics-dashboard-api-openapi.yml
  format: yaml
  label: SnapAPI Dashboard API
  slug: snapapi-pics-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-dashboard-api-openapi.yml
- filename: snapapi-pics-extract-api-openapi.yml
  format: yaml
  label: SnapAPI Extract API
  slug: snapapi-pics-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-extract-api-openapi.yml
- filename: snapapi-pics-health-api-openapi.yml
  format: yaml
  label: SnapAPI Health API
  slug: snapapi-pics-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-health-api-openapi.yml
- filename: snapapi-pics-pdf-api-openapi.yml
  format: yaml
  label: SnapAPI PDF API
  slug: snapapi-pics-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-pdf-api-openapi.yml
- filename: snapapi-pics-scrape-api-openapi.yml
  format: yaml
  label: SnapAPI Scrape API
  slug: snapapi-pics-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-scrape-api-openapi.yml
- filename: snapapi-pics-screenshot-api-openapi.yml
  format: yaml
  label: SnapAPI Screenshot API
  slug: snapapi-pics-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-screenshot-api-openapi.yml
- filename: snapapi-pics-storage-api-openapi.yml
  format: yaml
  label: SnapAPI Storage API
  slug: snapapi-pics-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-storage-api-openapi.yml
- filename: snapapi-pics-usage-api-openapi.yml
  format: yaml
  label: SnapAPI Usage API
  slug: snapapi-pics-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-usage-api-openapi.yml
- filename: snapapi-pics-utilities-api-openapi.yml
  format: yaml
  label: SnapAPI Utilities API
  slug: snapapi-pics-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-utilities-api-openapi.yml
- filename: snapapi-pics-video-api-openapi.yml
  format: yaml
  label: SnapAPI Video API
  slug: snapapi-pics-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-video-api-openapi.yml
- filename: snapapi-pics-webhooks-api-openapi.yml
  format: yaml
  label: SnapAPI Webhooks API
  slug: snapapi-pics-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi-pics/openapi/snapapi-pics-webhooks-api-openapi.yml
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
  domain: snapapi.pics
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: snapapi.pics
  https: false
  https_record:
    present: false
- host: api.snapapi.pics
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SnapAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapAPI, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SnapAPI
provider_slug: snapapi-pics
slug: snapapi-pics-domain-security
source_filename: snapapi-pics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapapi.pics\n  https_record:\n    present: false\n  https: false\n- host: api.snapapi.pics\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: snapapi.pics\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapapi-pics/security/snapapi-pics-domain-security.yml
summary_line: DMARC
tags:
- Screenshots
- PDF
- Video
- Web Scraping
- Content Extraction
- Markdown
- Metadata
- Headless Chromium
- Anti-Bot
- Proxies
- Artificial Intelligence
- Web Capture
- REST
- Developer Tools
---
