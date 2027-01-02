---
api_specs:
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric API Resource
  slug: nitric-api-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Schedule Resource
  slug: nitric-schedule-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Queue Resource
  slug: nitric-queue-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Topic Resource
  slug: nitric-topic-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Bucket Resource
  slug: nitric-bucket-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Key-Value Resource
  slug: nitric-keyvalue-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Secret Resource
  slug: nitric-secret-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Websocket Resource
  slug: nitric-websocket-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric SQL Database Resource
  slug: nitric-sql-resource
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric CLI
  slug: nitric-cli
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
- filename: nitric-openapi.yml
  format: yaml
  label: Nitric Provider Plugins
  slug: nitric-provider-plugins
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nitric/openapi/_original/nitric-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nitric.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 17 22:11:04 2027 GMT
  host: nitric.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nitric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nitric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nitric
provider_slug: nitric
slug: nitric-domain-security
source_filename: nitric-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nitric.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:11:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: nitric.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nitric/security/nitric-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Infrastructure from Code
- Cloud Framework
- SDK
- CLI
- Serverless
- Multi-Cloud
---
