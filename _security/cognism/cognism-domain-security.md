---
api_specs:
- filename: cognism-compliance-api-openapi.yml
  format: yaml
  label: Cognism Compliance API
  slug: cognism-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-compliance-api-openapi.yml
- filename: cognism-enrich-api-openapi.yml
  format: yaml
  label: Cognism Enrich API
  slug: cognism-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-enrich-api-openapi.yml
- filename: cognism-entitlement-api-openapi.yml
  format: yaml
  label: Cognism Entitlement API
  slug: cognism-entitlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-entitlement-api-openapi.yml
- filename: cognism-filter-api-openapi.yml
  format: yaml
  label: Cognism Filter API
  slug: cognism-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-filter-api-openapi.yml
- filename: cognism-redeem-api-openapi.yml
  format: yaml
  label: Cognism Redeem API
  slug: cognism-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-redeem-api-openapi.yml
- filename: cognism-search-api-openapi.yml
  format: yaml
  label: Cognism Search API
  slug: cognism-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cognism/openapi/cognism-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cognism.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 24 18:25:21 2027 GMT
  host: www.cognism.com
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
- cert_expires: Feb 26 13:53:37 2027 GMT
  host: developers.cognism.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 16:39:13 2027 GMT
  host: app.cognism.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cognism Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cognism, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cognism
provider_slug: cognism
slug: cognism-domain-security
source_filename: cognism-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cognism.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:25:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cognism.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:53:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.cognism.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 16:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cognism.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cognism/security/cognism-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Sales Intelligence
- B2B
- Data Enrichment
- Contact Data
- GDPR
- Intent Data
- Lead Generation
- Firmographics
- Technographics
- Company Data
- Prospecting
- Data as a Service
---
