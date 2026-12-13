---
api_specs:
- filename: lightroom-album-assets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Album Assets API
  slug: lightroom-album-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-album-assets-api-openapi.yml
- filename: lightroom-assets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Assets API
  slug: lightroom-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-assets-api-openapi.yml
- filename: lightroom-auto-straighten-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Auto Straighten API
  slug: lightroom-auto-straighten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-auto-straighten-api-openapi.yml
- filename: lightroom-auto-tone-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Auto Tone API
  slug: lightroom-auto-tone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-auto-tone-api-openapi.yml
- filename: lightroom-catalog-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Catalog API
  slug: lightroom-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-catalog-api-openapi.yml
- filename: lightroom-edit-image-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Edit Image API
  slug: lightroom-edit-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-edit-image-api-openapi.yml
- filename: lightroom-health-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Health API
  slug: lightroom-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-health-api-openapi.yml
- filename: lightroom-presets-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Presets API
  slug: lightroom-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-presets-api-openapi.yml
- filename: lightroom-renditions-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Renditions API
  slug: lightroom-renditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-renditions-api-openapi.yml
- filename: lightroom-albums-api-openapi.yml
  format: yaml
  label: Adobe Lightroom Albums API
  slug: lightroom-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightroom/openapi/lightroom-albums-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: adobe.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: adobe.io
  spf: true
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: www.adobe.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: developer.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  tls_version: TLSv1.2
- cert_expires: Jan 10 23:59:59 2027 GMT
  host: lr.adobe.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Adobe Lightroom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Lightroom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Lightroom
provider_slug: lightroom
slug: lightroom-domain-security
source_filename: lightroom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adobe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: lr.adobe.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adobe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: adobe.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightroom/security/lightroom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Storage
- Image Editing
- Metadata
- Photo Management
- Photography
---
