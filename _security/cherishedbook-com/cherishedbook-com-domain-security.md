---
api_specs:
- filename: cherishedbook-com-auth-api-openapi.yml
  format: yaml
  label: Cherished Book Auth API
  slug: cherishedbook-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-auth-api-openapi.yml
- filename: cherishedbook-com-contributions-api-openapi.yml
  format: yaml
  label: Cherished Book Contributions API
  slug: cherishedbook-com-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-contributions-api-openapi.yml
- filename: cherishedbook-com-me-api-openapi.yml
  format: yaml
  label: Cherished Book Me API
  slug: cherishedbook-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-me-api-openapi.yml
- filename: cherishedbook-com-memorials-api-openapi.yml
  format: yaml
  label: Cherished Book Memorials API
  slug: cherishedbook-com-memorials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-memorials-api-openapi.yml
- filename: cherishedbook-com-organization-api-openapi.yml
  format: yaml
  label: Cherished Book Organization API
  slug: cherishedbook-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-organization-api-openapi.yml
- filename: cherishedbook-com-owners-api-openapi.yml
  format: yaml
  label: Cherished Book Owners API
  slug: cherishedbook-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-owners-api-openapi.yml
- filename: cherishedbook-com-ping-api-openapi.yml
  format: yaml
  label: Cherished Book Ping API
  slug: cherishedbook-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cherishedbook-com/openapi/cherishedbook-com-ping-api-openapi.yml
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
  domain: cherishedbook.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 11:12:48 2027 GMT
  host: www.cherishedbook.com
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
- cert_expires: Feb  8 11:12:48 2027 GMT
  host: app.cherishedbook.com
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
name: Cherished Book Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cherished Book, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cherished Book
provider_slug: cherishedbook-com
slug: cherishedbook-com-domain-security
source_filename: cherishedbook-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cherishedbook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:12:48 2027 GMT\n  hsts: false\n- host: app.cherishedbook.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:12:48 2027 GMT\n  hsts: false\ndomains:\n- domain: cherishedbook.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cherishedbook-com/security/cherishedbook-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Memorials
- Online Memorials
- Funeral Services
- Grief Support
- Consumer
- MCP
- AI Agents
---
