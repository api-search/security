---
api_specs:
- filename: fetchai-hosting-v1-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v1 API
  slug: fetchai-hosting-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v1-api-openapi.yml
- filename: fetchai-hosting-v2-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v2 API
  slug: fetchai-hosting-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v2-api-openapi.yml
- filename: fetchai-internal-api-openapi.yml
  format: yaml
  label: Fetchai Internal API
  slug: fetchai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-internal-api-openapi.yml
- filename: fetchai-search-api-openapi.yml
  format: yaml
  label: Fetchai Search API
  slug: fetchai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fetch.ai
  spf: true
hosts:
- cert_expires: Feb  8 23:44:36 2027 GMT
  host: www.fetch.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fetchai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fetchai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fetchai
provider_slug: fetchai
slug: fetchai-domain-security
source_filename: fetchai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fetch.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:44:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fetch.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchai/security/fetchai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Blockchain
- Decentralized
- Autonomous Agents
---
