---
api_specs:
- filename: letagentsin-com-c-api-openapi.yml
  format: yaml
  label: letagentsin-com C API
  slug: letagentsin-com-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-c-api-openapi.yml
- filename: letagentsin-com-corpus-csv-api-openapi.yml
  format: yaml
  label: letagentsin-com Corpus.csv API
  slug: letagentsin-com-corpus-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-corpus-csv-api-openapi.yml
- filename: letagentsin-com-corpus-json-api-openapi.yml
  format: yaml
  label: letagentsin-com Corpus.json API
  slug: letagentsin-com-corpus-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-corpus-json-api-openapi.yml
- filename: letagentsin-com-mcp-api-openapi.yml
  format: yaml
  label: letagentsin-com MCP API
  slug: letagentsin-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-mcp-api-openapi.yml
- filename: letagentsin-com-scan-api-openapi.yml
  format: yaml
  label: letagentsin-com Scan API
  slug: letagentsin-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-scan-api-openapi.yml
- filename: letagentsin-com-visibility-api-openapi.yml
  format: yaml
  label: letagentsin-com Visibility API
  slug: letagentsin-com-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-visibility-api-openapi.yml
- filename: letagentsin-com-watch-api-openapi.yml
  format: yaml
  label: letagentsin-com Watch API
  slug: letagentsin-com-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/letagentsin-com/openapi/letagentsin-com-watch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: letagentsin.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 23:06:27 2027 GMT
  host: letagentsin.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: letagentsin-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for letagentsin-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: letagentsin-com
provider_slug: letagentsin-com
slug: letagentsin-com-domain-security
source_filename: letagentsin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: letagentsin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:06:27 2027 GMT\n  hsts: false\ndomains:\n- domain: letagentsin.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/letagentsin-com/security/letagentsin-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agent Audits
- Developer Tools
- API Testing
- Integration
---
