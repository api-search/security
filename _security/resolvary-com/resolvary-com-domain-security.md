---
api_specs:
- filename: resolvary-com-account-api-openapi.yml
  format: yaml
  label: Resolvary Account API
  slug: resolvary-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-account-api-openapi.yml
- filename: resolvary-com-find-email-api-openapi.yml
  format: yaml
  label: Resolvary Find Email API
  slug: resolvary-com-find-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-find-email-api-openapi.yml
- filename: resolvary-com-verify-email-api-openapi.yml
  format: yaml
  label: Resolvary Verify Email API
  slug: resolvary-com-verify-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/resolvary-com/openapi/resolvary-com-verify-email-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: resolvary.com
  spf: true
hosts:
- cert_expires: Feb 18 15:43:33 2027 GMT
  host: resolvary.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resolvary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resolvary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Resolvary
provider_slug: resolvary-com
slug: resolvary-com-domain-security
source_filename: resolvary-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resolvary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:43:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: resolvary.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resolvary-com/security/resolvary-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Email
- Verification
- MCP
- Chrome Extension
---
