---
api_specs:
- filename: rabbitsync-io-appservice-api-openapi.yml
  format: yaml
  label: RabbitSync App Service API
  slug: rabbitsync-io-appservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-appservice-api-openapi.yml
- filename: rabbitsync-io-callerservice-api-openapi.yml
  format: yaml
  label: RabbitSync Caller Service API
  slug: rabbitsync-io-callerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-callerservice-api-openapi.yml
- filename: rabbitsync-io-issueservice-api-openapi.yml
  format: yaml
  label: RabbitSync Issue Service API
  slug: rabbitsync-io-issueservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-issueservice-api-openapi.yml
- filename: rabbitsync-io-runservice-api-openapi.yml
  format: yaml
  label: RabbitSync Run Service API
  slug: rabbitsync-io-runservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-runservice-api-openapi.yml
- filename: rabbitsync-io-syncservice-api-openapi.yml
  format: yaml
  label: RabbitSync Sync Service API
  slug: rabbitsync-io-syncservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-syncservice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rabbitsync.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 25 05:30:56 2027 GMT
  host: rabbitsync.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RabbitSync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RabbitSync, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RabbitSync
provider_slug: rabbitsync-io
slug: rabbitsync-io-domain-security
source_filename: rabbitsync-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rabbitsync.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:30:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rabbitsync.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rabbitsync-io/security/rabbitsync-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Sync
- AI Mapping
- Two‑Way Sync
---
