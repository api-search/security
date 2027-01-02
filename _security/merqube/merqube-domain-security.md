---
api_specs:
- filename: merqube-helper-api-openapi.yml
  format: yaml
  label: MerQube Helper API
  slug: merqube-helper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-helper-api-openapi.yml
- filename: merqube-identifier-api-openapi.yml
  format: yaml
  label: MerQube Identifier API
  slug: merqube-identifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-identifier-api-openapi.yml
- filename: merqube-index-api-openapi.yml
  format: yaml
  label: MerQube Index API
  slug: merqube-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-index-api-openapi.yml
- filename: merqube-legacy-equity-security-api-openapi.yml
  format: yaml
  label: MerQube Legacy Equity Security API
  slug: merqube-legacy-equity-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-legacy-equity-security-api-openapi.yml
- filename: merqube-options-api-openapi.yml
  format: yaml
  label: MerQube Options API
  slug: merqube-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-options-api-openapi.yml
- filename: merqube-portfolio-handler-api-openapi.yml
  format: yaml
  label: MerQube Portfolio Handler API
  slug: merqube-portfolio-handler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-portfolio-handler-api-openapi.yml
- filename: merqube-security-api-openapi.yml
  format: yaml
  label: MerQube Security API
  slug: merqube-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-security-api-openapi.yml
- filename: merqube-security-list-api-openapi.yml
  format: yaml
  label: MerQube Security List API
  slug: merqube-security-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-security-list-api-openapi.yml
- filename: merqube-merqube-api-api-openapi.yml
  format: yaml
  label: MerQube MerQube API
  slug: merqube-merqube-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/merqube/openapi/merqube-merqube-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "ssl.com"
  - 0 issue "pki.goog"
  - 0 issuewild "amazonaws.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: merqube.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar  9 16:29:46 2027 GMT
  host: merqube.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 20:30:47 2027 GMT
  host: www.merqube.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 09:22:53 2027 GMT
  host: api.merqube.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MerQube Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MerQube, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MerQube
provider_slug: merqube
slug: merqube-domain-security
source_filename: merqube-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: merqube.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:29:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: www.merqube.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:30:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.merqube.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 09:22:53 2027 GMT\n  hsts: null\ndomains:\n- domain: merqube.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n\
  \  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/merqube/security/merqube-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Financial Services
- Index Data
- Market Data
- Capital Markets
- Investment Strategies
- Asset Management
- ETFs
- Structured Products
- Quantitative Finance
- OpenAPI
---
