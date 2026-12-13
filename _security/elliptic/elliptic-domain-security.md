---
api_specs:
- filename: elliptic-assets-api-openapi.yml
  format: yaml
  label: Elliptic Assets API
  slug: elliptic-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-assets-api-openapi.yml
- filename: elliptic-count-analyses-api-openapi.yml
  format: yaml
  label: Elliptic Count Analyses API
  slug: elliptic-count-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-count-analyses-api-openapi.yml
- filename: elliptic-criteria-api-openapi.yml
  format: yaml
  label: Elliptic Criteria API
  slug: elliptic-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-criteria-api-openapi.yml
- filename: elliptic-health-api-openapi.yml
  format: yaml
  label: Elliptic Health API
  slug: elliptic-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-health-api-openapi.yml
- filename: elliptic-risk-rules-api-openapi.yml
  format: yaml
  label: Elliptic Risk Rules API
  slug: elliptic-risk-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-risk-rules-api-openapi.yml
- filename: elliptic-sanctions-api-openapi.yml
  format: yaml
  label: Elliptic Sanctions API
  slug: elliptic-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-sanctions-api-openapi.yml
- filename: elliptic-screenings-api-openapi.yml
  format: yaml
  label: Elliptic Screenings API
  slug: elliptic-screenings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-screenings-api-openapi.yml
- filename: elliptic-transaction-analyses-api-openapi.yml
  format: yaml
  label: Elliptic Transaction Analyses API
  slug: elliptic-transaction-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-transaction-analyses-api-openapi.yml
- filename: elliptic-transaction-workflow-api-openapi.yml
  format: yaml
  label: Elliptic Transaction Workflow API
  slug: elliptic-transaction-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-transaction-workflow-api-openapi.yml
- filename: elliptic-tron-nodeintelligence-api-openapi.yml
  format: yaml
  label: Elliptic Tron NodeIntelligence API
  slug: elliptic-tron-nodeintelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-tron-nodeintelligence-api-openapi.yml
- filename: elliptic-users-api-openapi.yml
  format: yaml
  label: Elliptic Users API
  slug: elliptic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-users-api-openapi.yml
- filename: elliptic-wallet-analyses-api-openapi.yml
  format: yaml
  label: Elliptic Wallet Analyses API
  slug: elliptic-wallet-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-wallet-analyses-api-openapi.yml
- filename: elliptic-wallet-analyses-count-api-openapi.yml
  format: yaml
  label: Elliptic Wallet Analyses Count API
  slug: elliptic-wallet-analyses-count-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-wallet-analyses-count-api-openapi.yml
- filename: elliptic-wallet-workflow-api-openapi.yml
  format: yaml
  label: Elliptic Wallet Workflow API
  slug: elliptic-wallet-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-wallet-workflow-api-openapi.yml
- filename: elliptic-customers-api-openapi.yml
  format: yaml
  label: Elliptic Customers API
  slug: elliptic-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elliptic/openapi/elliptic-customers-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: elliptic.co
  spf: true
hosts:
- cert_expires: Feb 20 14:48:52 2027 GMT
  host: www.elliptic.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  8 02:40:15 2027 GMT
  host: developers.elliptic.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  4 00:51:50 2027 GMT
  host: aml-api.elliptic.co
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Elliptic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elliptic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elliptic
provider_slug: elliptic
slug: elliptic-domain-security
source_filename: elliptic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elliptic.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:48:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.elliptic.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 02:40:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aml-api.elliptic.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 00:51:50 2027 GMT\n  hsts: null\ndomains:\n- domain: elliptic.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elliptic/security/elliptic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Cryptocurrency
- Compliance
- AML
- Transaction Screening
- Wallet Screening
- Risk Scoring
- Analytics
---
