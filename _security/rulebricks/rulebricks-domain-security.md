---
api_specs:
- filename: rulebricks-assets-api-openapi.yml
  format: yaml
  label: Rulebricks Assets API
  slug: rulebricks-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-assets-api-openapi.yml
- filename: rulebricks-contexts-api-openapi.yml
  format: yaml
  label: Rulebricks Contexts API
  slug: rulebricks-contexts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-contexts-api-openapi.yml
- filename: rulebricks-decisions-api-openapi.yml
  format: yaml
  label: Rulebricks Decisions API
  slug: rulebricks-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-decisions-api-openapi.yml
- filename: rulebricks-flows-api-openapi.yml
  format: yaml
  label: Rulebricks Flows API
  slug: rulebricks-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-flows-api-openapi.yml
- filename: rulebricks-infrastructure-api-openapi.yml
  format: yaml
  label: Rulebricks Infrastructure API
  slug: rulebricks-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-infrastructure-api-openapi.yml
- filename: rulebricks-objects-api-openapi.yml
  format: yaml
  label: Rulebricks Objects API
  slug: rulebricks-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-objects-api-openapi.yml
- filename: rulebricks-rules-api-openapi.yml
  format: yaml
  label: Rulebricks Rules API
  slug: rulebricks-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-rules-api-openapi.yml
- filename: rulebricks-tests-api-openapi.yml
  format: yaml
  label: Rulebricks Tests API
  slug: rulebricks-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-tests-api-openapi.yml
- filename: rulebricks-users-api-openapi.yml
  format: yaml
  label: Rulebricks Users API
  slug: rulebricks-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-users-api-openapi.yml
- filename: rulebricks-values-api-openapi.yml
  format: yaml
  label: Rulebricks Values API
  slug: rulebricks-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rulebricks/openapi/rulebricks-values-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rulebricks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 23 12:41:16 2027 GMT
  host: rulebricks.com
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
name: Rulebricks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rulebricks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rulebricks
provider_slug: rulebricks
slug: rulebricks-domain-security
source_filename: rulebricks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rulebricks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 12:41:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rulebricks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rulebricks/security/rulebricks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Business Rules
- Decision Engine
- Decision Tables
- Rules Engine
- Workflow Automation
- Low-Code
- Artificial Intelligence
---
