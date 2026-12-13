---
api_specs:
- filename: elastix-health-api-openapi.yml
  format: yaml
  label: Elastix Health API
  slug: elastix-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-health-api-openapi.yml
- filename: elastix-models-api-openapi.yml
  format: yaml
  label: Elastix Models API
  slug: elastix-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-models-api-openapi.yml
- filename: elastix-chat-completions-api-openapi.yml
  format: yaml
  label: Elastix Chat Completions API
  slug: elastix-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-chat-completions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: elastix.ai
  spf: true
hosts:
- cert_expires: Jan 17 19:42:56 2027 GMT
  host: www.elastix.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 30 03:05:03 2027 GMT
  host: api.elastix.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elastix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elastix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elastix
provider_slug: elastix
slug: elastix-domain-security
source_filename: elastix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elastix.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.elastix.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:05:03 2027 GMT\n  hsts: null\ndomains:\n- domain: elastix.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elastix/security/elastix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
