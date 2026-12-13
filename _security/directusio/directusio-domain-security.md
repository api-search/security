---
api_specs:
- filename: directusio-api-openapi-generated.yml
  format: yaml
  label: Directus api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-api-openapi-generated.yml
- filename: directusio-core-openapi-generated.yml
  format: yaml
  label: Directus core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-core-openapi-generated.yml
- filename: directusio-getting-started-openapi-generated.yml
  format: yaml
  label: Directus getting started API
  slug: getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-getting-started-openapi-generated.yml
- filename: directusio-licensing-openapi-generated.yml
  format: yaml
  label: Directus licensing API
  slug: licensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/directusio/openapi/_ae-authored/directusio-licensing-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: directus.com
  spf: true
hosts:
- cert_expires: Feb 20 11:41:28 2027 GMT
  host: directus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Directus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Directus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Directus
provider_slug: directusio
slug: directusio-domain-security
source_filename: directusio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: directus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 11:41:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: directus.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/directusio/security/directusio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CMS
- Headless
- Open Source
---
