---
api_specs:
- filename: 0codekit-ai-api-openapi.yml
  format: yaml
  label: relyon AI API
  slug: 0codekit-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0codekit/openapi/0codekit-ai-api-openapi.yml
- filename: 0codekit-docs-api-openapi.yml
  format: yaml
  label: relyon Docs API
  slug: 0codekit-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0codekit/openapi/0codekit-docs-api-openapi.yml
- filename: 0codekit-image-api-openapi.yml
  format: yaml
  label: relyon Image API
  slug: 0codekit-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0codekit/openapi/0codekit-image-api-openapi.yml
- filename: 0codekit-mcp-api-openapi.yml
  format: yaml
  label: relyon MCP API
  slug: 0codekit-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0codekit/openapi/0codekit-mcp-api-openapi.yml
- filename: 0codekit-pdf-api-openapi.yml
  format: yaml
  label: relyon PDF API
  slug: 0codekit-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/0codekit/openapi/0codekit-pdf-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3800395326;validationmethods=dns-01"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 0codekit.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 13:21:06 2027 GMT
  host: www.0codekit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Dec 21 08:43:49 2026 GMT
  host: docs.0codekit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: relyon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for relyon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: relyon
provider_slug: 0codekit
slug: 0codekit-domain-security
source_filename: 0codekit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.0codekit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.0codekit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 21 08:43:49 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 0codekit.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3800395326;validationmethods=dns-01\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/0codekit/security/0codekit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Low-Code
- No-Code
- PDF Tools
- AI Integration
---
