---
api_specs:
- filename: taste-health-api-openapi.yml
  format: yaml
  label: Taste Health API
  slug: taste-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taste/openapi/taste-health-api-openapi.yml
- filename: taste-prompt-enhancement-api-openapi.yml
  format: yaml
  label: Taste Prompt Enhancement API
  slug: taste-prompt-enhancement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taste/openapi/taste-prompt-enhancement-api-openapi.yml
- filename: taste-taste-engine-api-api-openapi.yml
  format: yaml
  label: Taste Engine API
  slug: taste-taste-engine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taste/openapi/taste-taste-engine-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: tastelabs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 11 20:57:54 2027 GMT
  host: tastelabs.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 21:56:14 2027 GMT
  host: api.tastelabs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Taste Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taste, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Taste
provider_slug: taste
slug: taste-domain-security
source_filename: taste-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tastelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 20:57:54 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.tastelabs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 21:56:14 2027 GMT\n  hsts: null\ndomains:\n- domain: tastelabs.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/taste/security/taste-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Design
- Machine Learning
- Developer Tools
- Prompt Engineering
- Content Generation
---
