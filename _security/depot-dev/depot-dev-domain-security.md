---
api_specs:
- filename: depot-dev-buildkitservice-api-openapi.yml
  format: yaml
  label: Depot BuildKitService API
  slug: depot-dev-buildkitservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depot-dev/openapi/depot-dev-buildkitservice-api-openapi.yml
- filename: depot-dev-buildservice-api-openapi.yml
  format: yaml
  label: Depot BuildService API
  slug: depot-dev-buildservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depot-dev/openapi/depot-dev-buildservice-api-openapi.yml
- filename: depot-dev-projectservice-api-openapi.yml
  format: yaml
  label: Depot ProjectService API
  slug: depot-dev-projectservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/depot-dev/openapi/depot-dev-projectservice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: depot.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jun 22 16:25:45 2027 GMT
  host: depot.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 16:25:45 2027 GMT
  host: api.depot.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Depot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Depot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Depot
provider_slug: depot-dev
slug: depot-dev-domain-security
source_filename: depot-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: depot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 16:25:45 2027 GMT\n  hsts: false\n- host: api.depot.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 16:25:45 2027 GMT\n  hsts: false\ndomains:\n- domain: depot.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/depot-dev/security/depot-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Container Builds
- Docker
- Build Kit
- Remote Cache
- CI/CD
- GitHub Actions
- Developer Tools
---
