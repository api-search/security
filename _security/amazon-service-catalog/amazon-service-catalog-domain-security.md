---
api_specs:
- filename: amazon-service-catalog-portfolios-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Portfolios API
  slug: amazon-service-catalog-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolios-api-openapi.yml
- filename: amazon-service-catalog-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Products API
  slug: amazon-service-catalog-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-products-api-openapi.yml
- filename: amazon-service-catalog-provisioned-products-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Provisioned Products API
  slug: amazon-service-catalog-provisioned-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-products-api-openapi.yml
- filename: amazon-service-catalog-budget-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Budget API
  slug: amazon-service-catalog-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-budget-api-openapi.yml
- filename: amazon-service-catalog-constraint-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Constraint API
  slug: amazon-service-catalog-constraint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-constraint-api-openapi.yml
- filename: amazon-service-catalog-operations-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Operations API
  slug: amazon-service-catalog-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-operations-api-openapi.yml
- filename: amazon-service-catalog-portfolio-share-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Portfolio Share API
  slug: amazon-service-catalog-portfolio-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-portfolio-share-api-openapi.yml
- filename: amazon-service-catalog-principal-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Principal API
  slug: amazon-service-catalog-principal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-principal-api-openapi.yml
- filename: amazon-service-catalog-provisioned-product-plan-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioned Product Plan API
  slug: amazon-service-catalog-provisioned-product-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioned-product-plan-api-openapi.yml
- filename: amazon-service-catalog-provisioning-artifact-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Provisioning Artifact API
  slug: amazon-service-catalog-provisioning-artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-provisioning-artifact-api-openapi.yml
- filename: amazon-service-catalog-service-action-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Service Action API
  slug: amazon-service-catalog-service-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-service-action-api-openapi.yml
- filename: amazon-service-catalog-tag-option-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tag Option API
  slug: amazon-service-catalog-tag-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tag-option-api-openapi.yml
- filename: amazon-service-catalog-applications-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Applications API
  slug: amazon-service-catalog-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-applications-api-openapi.yml
- filename: amazon-service-catalog-attribute-groups-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Attribute Groups API
  slug: amazon-service-catalog-attribute-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-attribute-groups-api-openapi.yml
- filename: amazon-service-catalog-resources-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Resources API
  slug: amazon-service-catalog-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-resources-api-openapi.yml
- filename: amazon-service-catalog-tags-api-openapi.yml
  format: yaml
  label: Amazon Service Catalog Service Catalog Tags API
  slug: amazon-service-catalog-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-service-catalog/openapi/amazon-service-catalog-tags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: servicecatalog.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Service Catalog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Service Catalog, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Service Catalog
provider_slug: amazon-service-catalog
slug: amazon-service-catalog-domain-security
source_filename: amazon-service-catalog-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: servicecatalog.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-service-catalog/security/amazon-service-catalog-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- Cloud Governance
- Compliance
- IT Governance
- Service Catalog
---
