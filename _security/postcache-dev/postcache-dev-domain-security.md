---
api_specs:
- filename: postcache-dev-credits-api-openapi.yml
  format: yaml
  label: postcache Credits API
  slug: postcache-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-credits-api-openapi.yml
- filename: postcache-dev-m-api-openapi.yml
  format: yaml
  label: postcache M API
  slug: postcache-dev-m-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-m-api-openapi.yml
- filename: postcache-dev-media-api-openapi.yml
  format: yaml
  label: postcache Media API
  slug: postcache-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postcache-dev/openapi/postcache-dev-media-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postcache.dev
  spf: true
hosts:
- cert_expires: Jan  5 06:57:57 2027 GMT
  host: postcache.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: postcache Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for postcache, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: postcache
provider_slug: postcache-dev
slug: postcache-dev-domain-security
source_filename: postcache-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postcache.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 06:57:57 2027 GMT\n  hsts: false\ndomains:\n- domain: postcache.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postcache-dev/security/postcache-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Media
- Artificial Intelligence
- Hosting
- Payments
---
