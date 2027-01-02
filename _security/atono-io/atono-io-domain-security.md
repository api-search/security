---
api_specs:
- filename: atono-io-bugs-api-openapi.yml
  format: yaml
  label: Atono Bugs API
  slug: atono-io-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-bugs-api-openapi.yml
- filename: atono-io-flags-api-openapi.yml
  format: yaml
  label: Atono Flags API
  slug: atono-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-flags-api-openapi.yml
- filename: atono-io-stories-api-openapi.yml
  format: yaml
  label: Atono Stories API
  slug: atono-io-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-stories-api-openapi.yml
- filename: atono-io-teams-api-openapi.yml
  format: yaml
  label: Atono Teams API
  slug: atono-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-teams-api-openapi.yml
- filename: atono-io-users-api-openapi.yml
  format: yaml
  label: Atono Users API
  slug: atono-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-users-api-openapi.yml
- filename: atono-io-workflow-steps-api-openapi.yml
  format: yaml
  label: Atono Workflow Steps API
  slug: atono-io-workflow-steps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atono-io/openapi/atono-io-workflow-steps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: atono.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 17 01:18:17 2027 GMT
  host: atono.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Atono Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atono, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Atono
provider_slug: atono-io
slug: atono-io-domain-security
source_filename: atono-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atono.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 17 01:18:17 2027 GMT\n  hsts: false\ndomains:\n- domain: atono.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atono-io/security/atono-io-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Project Management
- Feature Flags
- Agile
- Product Management
- MCP
- Bug Tracking
---
