---
api_specs:
- filename: mathpix-strokes-api-openapi.yml
  format: yaml
  label: Mathpix Strokes API
  slug: mathpix-strokes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-strokes-api-openapi.yml
- filename: mathpix-app-tokens-api-openapi.yml
  format: yaml
  label: Mathpix App Tokens API
  slug: mathpix-app-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-app-tokens-api-openapi.yml
- filename: mathpix-batches-api-openapi.yml
  format: yaml
  label: Mathpix Batches API
  slug: mathpix-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-batches-api-openapi.yml
- filename: mathpix-conversions-api-openapi.yml
  format: yaml
  label: Mathpix Conversions API
  slug: mathpix-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-conversions-api-openapi.yml
- filename: mathpix-images-api-openapi.yml
  format: yaml
  label: Mathpix Images API
  slug: mathpix-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-images-api-openapi.yml
- filename: mathpix-usage-api-openapi.yml
  format: yaml
  label: Mathpix Usage API
  slug: mathpix-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-usage-api-openapi.yml
- filename: mathpix-documents-api-openapi.yml
  format: yaml
  label: Mathpix Documents API
  slug: mathpix-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mathpix/openapi/mathpix-documents-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: mathpix.com
  spf: true
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.mathpix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: docs.mathpix.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: api.mathpix.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mathpix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mathpix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mathpix
provider_slug: mathpix
slug: mathpix-domain-security
source_filename: mathpix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mathpix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mathpix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\n- host: api.mathpix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mathpix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mathpix/security/mathpix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- OCR
- STEM
- Math
- Chemistry
- Document Conversion
- PDF
- LaTeX
- Handwriting
- Artificial Intelligence
- Machine Learning
---
