---
api_specs:
- filename: the-san-francisco-compute-company-account-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Account API
  slug: the-san-francisco-compute-company-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-account-api-openapi.yml
- filename: the-san-francisco-compute-company-deployments-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Deployments API
  slug: the-san-francisco-compute-company-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-deployments-api-openapi.yml
- filename: the-san-francisco-compute-company-feature-flags-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Feature Flags API
  slug: the-san-francisco-compute-company-feature-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-feature-flags-api-openapi.yml
- filename: the-san-francisco-compute-company-images-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Images API
  slug: the-san-francisco-compute-company-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-images-api-openapi.yml
- filename: the-san-francisco-compute-company-instance-sku-catalog-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Instance SKU Catalog API
  slug: the-san-francisco-compute-company-instance-sku-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-instance-sku-catalog-api-openapi.yml
- filename: the-san-francisco-compute-company-instance-skus-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Instance SKUs API
  slug: the-san-francisco-compute-company-instance-skus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-instance-skus-api-openapi.yml
- filename: the-san-francisco-compute-company-instance-templates-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Instance Templates API
  slug: the-san-francisco-compute-company-instance-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-instance-templates-api-openapi.yml
- filename: the-san-francisco-compute-company-instances-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Instances API
  slug: the-san-francisco-compute-company-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-instances-api-openapi.yml
- filename: the-san-francisco-compute-company-orderbook-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Orderbook API
  slug: the-san-francisco-compute-company-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-orderbook-api-openapi.yml
- filename: the-san-francisco-compute-company-orders-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Orders API
  slug: the-san-francisco-compute-company-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-orders-api-openapi.yml
- filename: the-san-francisco-compute-company-pools-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Pools API
  slug: the-san-francisco-compute-company-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-pools-api-openapi.yml
- filename: the-san-francisco-compute-company-procurements-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Procurements API
  slug: the-san-francisco-compute-company-procurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-procurements-api-openapi.yml
- filename: the-san-francisco-compute-company-users-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Users API
  slug: the-san-francisco-compute-company-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-users-api-openapi.yml
- filename: the-san-francisco-compute-company-workspaces-api-openapi.yml
  format: yaml
  label: The San Francisco Compute Company Workspaces API
  slug: the-san-francisco-compute-company-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-san-francisco-compute-company/openapi/the-san-francisco-compute-company-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sfcompute.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  1 21:34:43 2027 GMT
  host: www.sfcompute.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 08:09:16 2027 GMT
  host: docs.sfcompute.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.sfcompute.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: The San Francisco Compute Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The San Francisco Compute Company, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: The San Francisco Compute Company
provider_slug: the-san-francisco-compute-company
slug: the-san-francisco-compute-company-domain-security
source_filename: the-san-francisco-compute-company-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 21:34:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:09:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.sfcompute.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sfcompute.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-san-francisco-compute-company/security/the-san-francisco-compute-company-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GPU
- Compute
- Cloud Infrastructure
- Artificial Intelligence
- Machine Learning
- Compute Marketplace
- Reselling
- Infrastructure
---
