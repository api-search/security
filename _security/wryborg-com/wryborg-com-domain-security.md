---
api_specs:
- filename: wryborg-com-changes-api-openapi.yml
  format: yaml
  label: Wryborg Changes API
  slug: wryborg-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-changes-api-openapi.yml
- filename: wryborg-com-entries-api-openapi.yml
  format: yaml
  label: Wryborg Entries API
  slug: wryborg-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-entries-api-openapi.yml
- filename: wryborg-com-meta-api-openapi.yml
  format: yaml
  label: Wryborg Meta API
  slug: wryborg-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-meta-api-openapi.yml
- filename: wryborg-com-recalls-api-openapi.yml
  format: yaml
  label: Wryborg Recalls API
  slug: wryborg-com-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-recalls-api-openapi.yml
- filename: wryborg-com-reference-api-openapi.yml
  format: yaml
  label: Wryborg Reference API
  slug: wryborg-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-reference-api-openapi.yml
- filename: wryborg-com-screening-api-openapi.yml
  format: yaml
  label: Wryborg Screening API
  slug: wryborg-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wryborg-com/openapi/wryborg-com-screening-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: wryborg.com
  spf: true
hosts:
- cert_expires: Jan 31 19:27:26 2027 GMT
  host: wryborg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wryborg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wryborg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wryborg
provider_slug: wryborg-com
slug: wryborg-com-domain-security
source_filename: wryborg-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wryborg.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:27:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wryborg.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wryborg-com/security/wryborg-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Compliance
- Screening
- Data
---
