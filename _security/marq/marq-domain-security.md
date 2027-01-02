---
api_specs:
- filename: marq-approvals-api-openapi.yml
  format: yaml
  label: Marq Approvals API
  slug: marq-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-approvals-api-openapi.yml
- filename: marq-datasetgrants-api-openapi.yml
  format: yaml
  label: Marq Data Set Grants API
  slug: marq-datasetgrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-datasetgrants-api-openapi.yml
- filename: marq-exportjobs-api-openapi.yml
  format: yaml
  label: Marq Export Jobs API
  slug: marq-exportjobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-exportjobs-api-openapi.yml
- filename: marq-folders-api-openapi.yml
  format: yaml
  label: Marq Folders API
  slug: marq-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-folders-api-openapi.yml
- filename: marq-print-api-openapi.yml
  format: yaml
  label: Marq Print API
  slug: marq-print-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-print-api-openapi.yml
- filename: marq-projects-api-openapi.yml
  format: yaml
  label: Marq Projects API
  slug: marq-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-projects-api-openapi.yml
- filename: marq-sourcegrants-api-openapi.yml
  format: yaml
  label: Marq Source Grants API
  slug: marq-sourcegrants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-sourcegrants-api-openapi.yml
- filename: marq-template-categories-api-openapi.yml
  format: yaml
  label: Marq Template Categories API
  slug: marq-template-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-template-categories-api-openapi.yml
- filename: marq-templates-api-openapi.yml
  format: yaml
  label: Marq Templates API
  slug: marq-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-templates-api-openapi.yml
- filename: marq-token-api-openapi.yml
  format: yaml
  label: Marq Token API
  slug: marq-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-token-api-openapi.yml
- filename: marq-users-api-openapi.yml
  format: yaml
  label: Marq Users API
  slug: marq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-users-api-openapi.yml
- filename: marq-webhooks-api-openapi.yml
  format: yaml
  label: Marq Webhooks API
  slug: marq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-webhooks-api-openapi.yml
- filename: marq-data-sources-api-openapi.yml
  format: yaml
  label: Marq Data Sources API
  slug: marq-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marq/openapi/marq-data-sources-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: marq.com
  spf: true
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.marq.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Marq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marq, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Marq
provider_slug: marq
slug: marq-domain-security
source_filename: marq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.marq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: marq.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marq/security/marq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brands
- Software-as-a-Service
- Design
- Marketing
---
