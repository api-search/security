---
api_specs:
- filename: ecocheck-ai-about-api-openapi.yml
  format: yaml
  label: EcoCheck About API
  slug: ecocheck-ai-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-about-api-openapi.yml
- filename: ecocheck-ai-articles-api-openapi.yml
  format: yaml
  label: EcoCheck Articles API
  slug: ecocheck-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-articles-api-openapi.yml
- filename: ecocheck-ai-cbam-api-openapi.yml
  format: yaml
  label: EcoCheck Cbam API
  slug: ecocheck-ai-cbam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-cbam-api-openapi.yml
- filename: ecocheck-ai-health-api-openapi.yml
  format: yaml
  label: EcoCheck Health API
  slug: ecocheck-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-health-api-openapi.yml
- filename: ecocheck-ai-obligation-api-openapi.yml
  format: yaml
  label: EcoCheck Obligation API
  slug: ecocheck-ai-obligation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-obligation-api-openapi.yml
- filename: ecocheck-ai-pricing-api-openapi.yml
  format: yaml
  label: EcoCheck Pricing API
  slug: ecocheck-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-pricing-api-openapi.yml
- filename: ecocheck-ai-regulations-api-openapi.yml
  format: yaml
  label: EcoCheck Regulations API
  slug: ecocheck-ai-regulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-regulations-api-openapi.yml
- filename: ecocheck-ai-search-api-openapi.yml
  format: yaml
  label: EcoCheck Search API
  slug: ecocheck-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-search-api-openapi.yml
- filename: ecocheck-ai-services-api-openapi.yml
  format: yaml
  label: EcoCheck Services API
  slug: ecocheck-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ecocheck-ai/openapi/ecocheck-ai-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: ecocheck.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: ecocheck.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  3 11:37:14 2027 GMT
  host: ecocheck.ai
  hsts: true
  hsts_max_age: 31536000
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
name: EcoCheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EcoCheck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: EcoCheck
provider_slug: ecocheck-ai
slug: ecocheck-ai-domain-security
source_filename: ecocheck-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ecocheck.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:37:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ecocheck.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: ecocheck.ai\n   \
  \   alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ecocheck-ai/security/ecocheck-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Greenhouse Gas
- Emissions
- Vietnam
- Software-as-a-Service
- Climate
---
