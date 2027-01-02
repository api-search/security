---
api_specs:
- filename: passalong-dev-board-api-openapi.yml
  format: yaml
  label: Passalong Board API
  slug: passalong-dev-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-board-api-openapi.yml
- filename: passalong-dev-log-api-openapi.yml
  format: yaml
  label: Passalong Log API
  slug: passalong-dev-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-log-api-openapi.yml
- filename: passalong-dev-me-api-openapi.yml
  format: yaml
  label: Passalong Me API
  slug: passalong-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-me-api-openapi.yml
- filename: passalong-dev-projects-api-openapi.yml
  format: yaml
  label: Passalong Projects API
  slug: passalong-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-projects-api-openapi.yml
- filename: passalong-dev-shots-api-openapi.yml
  format: yaml
  label: Passalong Shots API
  slug: passalong-dev-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-shots-api-openapi.yml
- filename: passalong-dev-take-api-openapi.yml
  format: yaml
  label: Passalong Take API
  slug: passalong-dev-take-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-take-api-openapi.yml
- filename: passalong-dev-tasks-api-openapi.yml
  format: yaml
  label: Passalong Tasks API
  slug: passalong-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-tasks-api-openapi.yml
- filename: passalong-dev-uploads-api-openapi.yml
  format: yaml
  label: Passalong Uploads API
  slug: passalong-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-uploads-api-openapi.yml
- filename: passalong-dev-w-api-openapi.yml
  format: yaml
  label: Passalong W API
  slug: passalong-dev-w-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-w-api-openapi.yml
- filename: passalong-dev-work-api-openapi.yml
  format: yaml
  label: Passalong Work API
  slug: passalong-dev-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-work-api-openapi.yml
- filename: passalong-dev-working-api-openapi.yml
  format: yaml
  label: Passalong Working API
  slug: passalong-dev-working-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passalong-dev/openapi/passalong-dev-working-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: passalong.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 14:46:46 2027 GMT
  host: passalong.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Passalong Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passalong, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Passalong
provider_slug: passalong-dev
slug: passalong-dev-domain-security
source_filename: passalong-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: passalong.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:46:46 2027 GMT\n  hsts: false\ndomains:\n- domain: passalong.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passalong-dev/security/passalong-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Collaboration
- Productivity
- Agents
- Platform
---
