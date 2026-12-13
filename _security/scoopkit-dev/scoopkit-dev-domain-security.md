---
api_specs:
- filename: scoopkit-dev-auth-api-openapi.yml
  format: yaml
  label: Scoopkit Auth API
  slug: scoopkit-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-auth-api-openapi.yml
- filename: scoopkit-dev-demo-api-openapi.yml
  format: yaml
  label: Scoopkit Demo API
  slug: scoopkit-dev-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-demo-api-openapi.yml
- filename: scoopkit-dev-events-api-openapi.yml
  format: yaml
  label: Scoopkit Events API
  slug: scoopkit-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-events-api-openapi.yml
- filename: scoopkit-dev-health-api-openapi.yml
  format: yaml
  label: Scoopkit Health API
  slug: scoopkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-health-api-openapi.yml
- filename: scoopkit-dev-search-api-openapi.yml
  format: yaml
  label: Scoopkit Search API
  slug: scoopkit-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-search-api-openapi.yml
- filename: scoopkit-dev-taxonomy-api-openapi.yml
  format: yaml
  label: Scoopkit Taxonomy API
  slug: scoopkit-dev-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-taxonomy-api-openapi.yml
- filename: scoopkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: Scoopkit Webhooks API
  slug: scoopkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoopkit-dev/openapi/scoopkit-dev-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scoopkit.dev
  spf: false
hosts:
- cert_expires: Dec 26 07:43:27 2026 GMT
  host: scoopkit.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scoopkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scoopkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Scoopkit
provider_slug: scoopkit-dev
slug: scoopkit-dev-domain-security
source_filename: scoopkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scoopkit.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 07:43:27 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scoopkit.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scoopkit-dev/security/scoopkit-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- News
- Event
- Open Source
---
