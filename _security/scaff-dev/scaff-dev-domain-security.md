---
api_specs:
- filename: scaff-dev-search-api-openapi.yml
  format: yaml
  label: Scaff Search Search API
  slug: scaff-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaff-dev/openapi/scaff-dev-search-api-openapi.yml
- filename: scaff-dev-status-api-openapi.yml
  format: yaml
  label: Scaff Search Status API
  slug: scaff-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaff-dev/openapi/scaff-dev-status-api-openapi.yml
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
  domain: scaff.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: scaff.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''scaff.dev''.'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scaff Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scaff Search, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Scaff Search
provider_slug: scaff-dev
slug: scaff-dev-domain-security
source_filename: scaff-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scaff.dev\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''scaff.dev''.'\n  hsts: null\ndomains:\n- domain: scaff.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scaff-dev/security/scaff-dev-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Search
- Web Search
- Metasearch
- MCP
- AI Agents
- Security Research
---
