---
api_specs:
- filename: svgicons-com-auth-api-openapi.yml
  format: yaml
  label: SVG Icons Auth API
  slug: svgicons-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-auth-api-openapi.yml
- filename: svgicons-com-exports-api-openapi.yml
  format: yaml
  label: SVG Icons Exports API
  slug: svgicons-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-exports-api-openapi.yml
- filename: svgicons-com-icon-collections-api-openapi.yml
  format: yaml
  label: SVG Icons Icon Collections API
  slug: svgicons-com-icon-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icon-collections-api-openapi.yml
- filename: svgicons-com-icons-api-openapi.yml
  format: yaml
  label: SVG Icons Icons API
  slug: svgicons-com-icons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-icons-api-openapi.yml
- filename: svgicons-com-search-api-openapi.yml
  format: yaml
  label: SVG Icons Search API
  slug: svgicons-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgicons-com/openapi/svgicons-com-search-api-openapi.yml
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
  domain: svgicons.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 11:07:42 2027 GMT
  host: svgicons.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SVG Icons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVG Icons, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SVG Icons
provider_slug: svgicons-com
slug: svgicons-com-domain-security
source_filename: svgicons-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svgicons.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:07:42 2027 GMT\n  hsts: false\ndomains:\n- domain: svgicons.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svgicons-com/security/svgicons-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Icons
- SVG
- Open Source
---
