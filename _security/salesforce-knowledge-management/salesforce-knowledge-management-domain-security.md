---
api_specs:
- filename: salesforce-knowledge-management-articles-api-openapi.yml
  format: yaml
  label: Salesforce Knowledge Management Articles API
  slug: salesforce-knowledge-management-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-knowledge-management/openapi/salesforce-knowledge-management-articles-api-openapi.yml
- filename: salesforce-knowledge-management-categories-api-openapi.yml
  format: yaml
  label: Salesforce Knowledge Management Categories API
  slug: salesforce-knowledge-management-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-knowledge-management/openapi/salesforce-knowledge-management-categories-api-openapi.yml
- filename: salesforce-knowledge-management-search-api-openapi.yml
  format: yaml
  label: Salesforce Knowledge Management Search API
  slug: salesforce-knowledge-management-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-knowledge-management/openapi/salesforce-knowledge-management-search-api-openapi.yml
- filename: salesforce-knowledge-management-suggestions-api-openapi.yml
  format: yaml
  label: Salesforce Knowledge Management Suggestions API
  slug: salesforce-knowledge-management-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-knowledge-management/openapi/salesforce-knowledge-management-suggestions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: salesforce.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - notion
  - stripe
  - zoom
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.salesforce.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: developer.salesforce.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: yourinstance.salesforce.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Salesforce Knowledge Management Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Salesforce Knowledge Management, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Salesforce Knowledge Management
provider_slug: salesforce-knowledge-management
slug: salesforce-knowledge-management-domain-security
source_filename: salesforce-knowledge-management-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: developer.salesforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\n- host: yourinstance.salesforce.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: salesforce.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - notion\n  - stripe\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salesforce-knowledge-management/security/salesforce-knowledge-management-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Articles
- CRM
- Customer Service
- Documentation
- Knowledge Management
- Support
---
