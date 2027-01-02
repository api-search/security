---
api_specs:
- filename: megido-io-domains-and-profiles-api-openapi.yml
  format: yaml
  label: Megido Domains and profiles API
  slug: megido-io-domains-and-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-domains-and-profiles-api-openapi.yml
- filename: megido-io-keys-api-openapi.yml
  format: yaml
  label: Megido Keys API
  slug: megido-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-keys-api-openapi.yml
- filename: megido-io-niches-and-projects-api-openapi.yml
  format: yaml
  label: Megido Niches and projects API
  slug: megido-io-niches-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-niches-and-projects-api-openapi.yml
- filename: megido-io-service-api-openapi.yml
  format: yaml
  label: Megido Service API
  slug: megido-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-service-api-openapi.yml
- filename: megido-io-tasks-api-openapi.yml
  format: yaml
  label: Megido Tasks API
  slug: megido-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megido-io/openapi/megido-io-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: megido.io
  spf: true
hosts:
- cert_expires: Mar  4 10:17:33 2027 GMT
  host: megido.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Megido Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Megido, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Megido
provider_slug: megido-io
slug: megido-io-domain-security
source_filename: megido-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: megido.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 10:17:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: megido.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/megido-io/security/megido-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Market Research
- Artificial Intelligence
- Data
- Revenue
---
