---
api_specs:
- filename: secure-flows-com-ai-optional-api-openapi.yml
  format: yaml
  label: secure-flows-com AI Optional API
  slug: secure-flows-com-ai-optional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-ai-optional-api-openapi.yml
- filename: secure-flows-com-ai-safe-api-openapi.yml
  format: yaml
  label: secure-flows-com AI Safe API
  slug: secure-flows-com-ai-safe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-ai-safe-api-openapi.yml
- filename: secure-flows-com-applications-api-openapi.yml
  format: yaml
  label: secure-flows-com Applications API
  slug: secure-flows-com-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-applications-api-openapi.yml
- filename: secure-flows-com-audit-api-openapi.yml
  format: yaml
  label: secure-flows-com Audit API
  slug: secure-flows-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-audit-api-openapi.yml
- filename: secure-flows-com-hosted-ui-api-openapi.yml
  format: yaml
  label: secure-flows-com Hosted UI API
  slug: secure-flows-com-hosted-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-hosted-ui-api-openapi.yml
- filename: secure-flows-com-human-only-api-openapi.yml
  format: yaml
  label: secure-flows-com Human Only API
  slug: secure-flows-com-human-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-human-only-api-openapi.yml
- filename: secure-flows-com-users-api-openapi.yml
  format: yaml
  label: secure-flows-com Users API
  slug: secure-flows-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secure-flows-com/openapi/secure-flows-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secure-flows.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 23:59:57 2027 GMT
  host: secure-flows.com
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
- cert_expires: Mar  8 10:53:51 2027 GMT
  host: www.secure-flows.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: secure-flows-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for secure-flows-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: secure-flows-com
provider_slug: secure-flows-com
slug: secure-flows-com-domain-security
source_filename: secure-flows-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: secure-flows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:59:57 2027 GMT\n  hsts: false\n- host: www.secure-flows.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:53:51 2027 GMT\n  hsts: false\ndomains:\n- domain: secure-flows.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/secure-flows-com/security/secure-flows-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Security
- Data-Encryption
- No-Code
- Authentication
---
