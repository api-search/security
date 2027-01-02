---
api_specs:
- filename: parsewise-agents-api-openapi.yml
  format: yaml
  label: Parsewise Agents API
  slug: parsewise-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-agents-api-openapi.yml
- filename: parsewise-dimensions-api-openapi.yml
  format: yaml
  label: Parsewise Dimensions API
  slug: parsewise-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-dimensions-api-openapi.yml
- filename: parsewise-documents-api-openapi.yml
  format: yaml
  label: Parsewise Documents API
  slug: parsewise-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-documents-api-openapi.yml
- filename: parsewise-extract-api-openapi.yml
  format: yaml
  label: Parsewise Extract API
  slug: parsewise-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extract-api-openapi.yml
- filename: parsewise-extractions-api-openapi.yml
  format: yaml
  label: Parsewise Extractions API
  slug: parsewise-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-extractions-api-openapi.yml
- filename: parsewise-file-edit-api-openapi.yml
  format: yaml
  label: Parsewise File Edit API
  slug: parsewise-file-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-file-edit-api-openapi.yml
- filename: parsewise-projects-api-openapi.yml
  format: yaml
  label: Parsewise Projects API
  slug: parsewise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-projects-api-openapi.yml
- filename: parsewise-results-api-openapi.yml
  format: yaml
  label: Parsewise Results API
  slug: parsewise-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-results-api-openapi.yml
- filename: parsewise-tags-api-openapi.yml
  format: yaml
  label: Parsewise Tags API
  slug: parsewise-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-tags-api-openapi.yml
- filename: parsewise-webhooks-api-openapi.yml
  format: yaml
  label: Parsewise Webhooks API
  slug: parsewise-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-webhooks-api-openapi.yml
- filename: parsewise-workflows-api-openapi.yml
  format: yaml
  label: Parsewise Workflows API
  slug: parsewise-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsewise/openapi/parsewise-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parsewise.ai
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
- cert_expires: Mar  1 19:25:39 2027 GMT
  host: parsewise.ai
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
name: Parsewise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parsewise, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Parsewise
provider_slug: parsewise
slug: parsewise-domain-security
source_filename: parsewise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: parsewise.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:25:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: parsewise.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parsewise/security/parsewise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Underwriting
- Claims
- Portfolio Analytics
- Artificial Intelligence
- Brokerage
- MGAs
---
