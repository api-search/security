---
api_specs:
- filename: tenjin-sh-docs-lookup-api-openapi.yml
  format: yaml
  label: Tenjin Docs Lookup API
  slug: tenjin-sh-docs-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-docs-lookup-api-openapi.yml
- filename: tenjin-sh-feedback-api-openapi.yml
  format: yaml
  label: Tenjin Feedback API
  slug: tenjin-sh-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-feedback-api-openapi.yml
- filename: tenjin-sh-health-api-openapi.yml
  format: yaml
  label: Tenjin Health API
  slug: tenjin-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-health-api-openapi.yml
- filename: tenjin-sh-phone-lookup-api-openapi.yml
  format: yaml
  label: Tenjin Phone Lookup API
  slug: tenjin-sh-phone-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-phone-lookup-api-openapi.yml
- filename: tenjin-sh-x402-router-api-openapi.yml
  format: yaml
  label: Tenjin X402 Router API
  slug: tenjin-sh-x402-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenjin-sh/openapi/tenjin-sh-x402-router-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tenjin.sh
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 22:25:00 2027 GMT
  host: tenjin.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tenjin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tenjin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Tenjin
provider_slug: tenjin-sh
slug: tenjin-sh-domain-security
source_filename: tenjin-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tenjin.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:25:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tenjin.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tenjin-sh/security/tenjin-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Tool Router
- Pay-per-use
- Automation
- Coding Agents
---
