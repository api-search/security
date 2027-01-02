---
api_specs:
- filename: snapapi-metadata-api-openapi.yml
  format: yaml
  label: SnapAPI Metadata API
  slug: snapapi-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-metadata-api-openapi.yml
- filename: snapapi-pdf-api-openapi.yml
  format: yaml
  label: SnapAPI Pdf API
  slug: snapapi-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-pdf-api-openapi.yml
- filename: snapapi-screenshot-api-openapi.yml
  format: yaml
  label: SnapAPI Screenshot API
  slug: snapapi-screenshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-screenshot-api-openapi.yml
- filename: snapapi-signup-api-openapi.yml
  format: yaml
  label: SnapAPI Signup API
  slug: snapapi-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-signup-api-openapi.yml
- filename: snapapi-text-api-openapi.yml
  format: yaml
  label: SnapAPI Text API
  slug: snapapi-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-text-api-openapi.yml
- filename: snapapi-usage-api-openapi.yml
  format: yaml
  label: SnapAPI Usage API
  slug: snapapi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapapi/openapi/snapapi-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: michaelcli.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 29 17:59:08 2027 GMT
  host: snap.michaelcli.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SnapAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnapAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SnapAPI
provider_slug: snapapi
slug: snapapi-domain-security
source_filename: snapapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snap.michaelcli.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:59:08 2027 GMT\n  hsts: null\ndomains:\n- domain: michaelcli.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapapi/security/snapapi-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Screenshots
- Website Screenshots
- Metadata Extraction
- Text Extraction
- PDF Generation
- Headless Chromium
- Web Scraping
- Developer Tools
- REST
---
