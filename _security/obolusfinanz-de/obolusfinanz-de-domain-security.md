---
api_specs:
- filename: obolusfinanz-de-mcp-api-openapi.yml
  format: yaml
  label: Obolus MCP API
  slug: obolusfinanz-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-mcp-api-openapi.yml
- filename: obolusfinanz-de-resources-api-openapi.yml
  format: yaml
  label: Obolus Resources API
  slug: obolusfinanz-de-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-resources-api-openapi.yml
- filename: obolusfinanz-de-tools-api-openapi.yml
  format: yaml
  label: Obolus Tools API
  slug: obolusfinanz-de-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-tools-api-openapi.yml
- filename: obolusfinanz-de-open-api-api-openapi.yml
  format: yaml
  label: Obolus Open API
  slug: obolusfinanz-de-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-open-api-api-openapi.yml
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
  domain: obolusfinanz.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 21:41:06 2027 GMT
  host: obolusfinanz.de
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
- cert_expires: Mar  5 23:14:34 2027 GMT
  host: www.obolusfinanz.de
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Obolus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Obolus, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Obolus
provider_slug: obolusfinanz-de
slug: obolusfinanz-de-domain-security
source_filename: obolusfinanz-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: obolusfinanz.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:41:06 2027 GMT\n  hsts: false\n- host: www.obolusfinanz.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:14:34 2027 GMT\n  hsts: null\ndomains:\n- domain: obolusfinanz.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/obolusfinanz-de/security/obolusfinanz-de-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- Relocation
- Tools
- Salary
---
