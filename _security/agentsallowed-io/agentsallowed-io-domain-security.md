---
api_specs:
- filename: agentsallowed-io-all-csv-api-openapi.yml
  format: yaml
  label: Agents Allowed All.csv API
  slug: agentsallowed-io-all-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-csv-api-openapi.yml
- filename: agentsallowed-io-all-json-api-openapi.yml
  format: yaml
  label: Agents Allowed All.json API
  slug: agentsallowed-io-all-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-json-api-openapi.yml
- filename: agentsallowed-io-changes-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes API
  slug: agentsallowed-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-api-openapi.yml
- filename: agentsallowed-io-changes-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes.json API
  slug: agentsallowed-io-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-json-api-openapi.yml
- filename: agentsallowed-io-check-api-openapi.yml
  format: yaml
  label: Agents Allowed Check API
  slug: agentsallowed-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-check-api-openapi.yml
- filename: agentsallowed-io-domains-api-openapi.yml
  format: yaml
  label: Agents Allowed Domains API
  slug: agentsallowed-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-domains-api-openapi.yml
- filename: agentsallowed-io-index-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Index.json API
  slug: agentsallowed-io-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-index-json-api-openapi.yml
- filename: agentsallowed-io-reports-api-openapi.yml
  format: yaml
  label: Agents Allowed Reports API
  slug: agentsallowed-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-reports-api-openapi.yml
- filename: agentsallowed-io-submissions-api-openapi.yml
  format: yaml
  label: Agents Allowed Submissions API
  slug: agentsallowed-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-submissions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentsallowed.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  4 21:20:39 2027 GMT
  host: agentsallowed.io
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
name: Agents Allowed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agents Allowed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Agents Allowed
provider_slug: agentsallowed-io
slug: agentsallowed-io-domain-security
source_filename: agentsallowed-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentsallowed.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:20:39 2027 GMT\n  hsts: false\ndomains:\n- domain: agentsallowed.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentsallowed-io/security/agentsallowed-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- Agent Access
- Directory
- MCP
- A2A
- Agentic Commerce
- Open Data
---
