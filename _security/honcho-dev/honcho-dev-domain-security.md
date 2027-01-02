---
api_specs:
- filename: honcho-dev-apps-api-openapi.yml
  format: yaml
  label: Honcho Apps API
  slug: honcho-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-apps-api-openapi.yml
- filename: honcho-dev-collections-api-openapi.yml
  format: yaml
  label: Honcho Collections API
  slug: honcho-dev-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-collections-api-openapi.yml
- filename: honcho-dev-documents-api-openapi.yml
  format: yaml
  label: Honcho Documents API
  slug: honcho-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-documents-api-openapi.yml
- filename: honcho-dev-keys-api-openapi.yml
  format: yaml
  label: Honcho Keys API
  slug: honcho-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-keys-api-openapi.yml
- filename: honcho-dev-messages-api-openapi.yml
  format: yaml
  label: Honcho Messages API
  slug: honcho-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-messages-api-openapi.yml
- filename: honcho-dev-metamessages-api-openapi.yml
  format: yaml
  label: Honcho Metamessages API
  slug: honcho-dev-metamessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-metamessages-api-openapi.yml
- filename: honcho-dev-sessions-api-openapi.yml
  format: yaml
  label: Honcho Sessions API
  slug: honcho-dev-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-sessions-api-openapi.yml
- filename: honcho-dev-users-api-openapi.yml
  format: yaml
  label: Honcho Users API
  slug: honcho-dev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honcho-dev/openapi/honcho-dev-users-api-openapi.yml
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
  domain: honcho.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:58:16 2027 GMT
  host: honcho.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: demo.honcho.dev
  https: false
  https_record:
    present: false
- cert_expires: Jan 31 13:03:59 2027 GMT
  host: api.honcho.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Honcho Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Honcho, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Honcho
provider_slug: honcho-dev
slug: honcho-dev-domain-security
source_filename: honcho-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: honcho.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:58:16 2027 GMT\n  hsts: false\n- host: demo.honcho.dev\n  https_record:\n    present: false\n  https: false\n- host: api.honcho.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:03:59 2027 GMT\n  hsts: null\ndomains:\n- domain: honcho.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honcho-dev/security/honcho-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Memory
- Open Source
- Agents
- Platform
---
