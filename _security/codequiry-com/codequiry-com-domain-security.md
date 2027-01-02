---
api_specs:
- filename: codequiry-com-auth-api-openapi.yml
  format: yaml
  label: Codequiry Auth API
  slug: codequiry-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-auth-api-openapi.yml
- filename: codequiry-com-checks-api-openapi.yml
  format: yaml
  label: Codequiry Checks API
  slug: codequiry-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-checks-api-openapi.yml
- filename: codequiry-com-reference-api-openapi.yml
  format: yaml
  label: Codequiry Reference API
  slug: codequiry-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-reference-api-openapi.yml
- filename: codequiry-com-results-api-openapi.yml
  format: yaml
  label: Codequiry Results API
  slug: codequiry-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-results-api-openapi.yml
- filename: codequiry-com-run-api-openapi.yml
  format: yaml
  label: Codequiry Run API
  slug: codequiry-com-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-run-api-openapi.yml
- filename: codequiry-com-submissions-api-openapi.yml
  format: yaml
  label: Codequiry Submissions API
  slug: codequiry-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codequiry-com/openapi/codequiry-com-submissions-api-openapi.yml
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
  domain: codequiry.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 17:29:24 2027 GMT
  host: codequiry.com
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
name: Codequiry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codequiry, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Codequiry
provider_slug: codequiry-com
slug: codequiry-com-domain-security
source_filename: codequiry-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codequiry.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:29:24 2027 GMT\n  hsts: false\ndomains:\n- domain: codequiry.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codequiry-com/security/codequiry-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Code Plagiarism
- AI Code Detection
- Education
- Source Code Analysis
- Academic Integrity
- MCP
---
