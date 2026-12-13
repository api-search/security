---
api_specs:
- filename: service-cloud-bot-api-openapi.yml
  format: yaml
  label: Salesforce Service Cloud APIs Bot API
  slug: service-cloud-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/service-cloud/openapi/service-cloud-bot-api-openapi.yml
- filename: service-cloud-health-api-openapi.yml
  format: yaml
  label: Salesforce Service Cloud APIs Health API
  slug: service-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/service-cloud/openapi/service-cloud-health-api-openapi.yml
- filename: service-cloud-versions-api-openapi.yml
  format: yaml
  label: Salesforce Service Cloud APIs Versions API
  slug: service-cloud-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/service-cloud/openapi/service-cloud-versions-api-openapi.yml
certification_count: 4
certifications:
- IRAP
- PCI DSS
- ACSC Essential 8
- ENS
description: ''
kind: trust-center
layout: security
name: Salesforce Service Cloud APIs Trust Center
name_suffix: Trust Center
overview: Salesforce Service Cloud APIs maintains a public trust center documenting IRAP, PCI DSS, ACSC Essential 8, and ENS compliance.
provider_name: Salesforce Service Cloud APIs
provider_slug: service-cloud
slug: service-cloud-trust-center
source_filename: service-cloud-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-08-27'\nmethod: searched\nsource: https://trust.salesforce.com/, https://compliance.salesforce.com/, https://security.salesforce.com/\n  and https://api.status.salesforce.com/v1/instances/status/preview (all probed 2026-08-27)\ntrust_center:\n  published: true\n  url: https://trust.salesforce.com/\n  http_status: 200\n  title: Salesforce Trust\n  note: 'Salesforce runs three separate public surfaces rather than one trust portal: Trust (live availability\n    and security status), Compliance (the certification document library) and Security (programme and\n    product-security guidance).'\nsurfaces:\n- name: Salesforce Trust\n  url: https://trust.salesforce.com/\n  http_status: 200\n  covers:\n  - availability\n  - incident history\n  - maintenance\n  - security advisories\n- name: Salesforce Compliance Site\n  url: https://compliance.salesforce.com/\n  http_status: 200\n  covers:\n  - certifications\n  - attestations\n  - audit reports\n  document_library:\
  \ https://compliance.salesforce.com/en/documents\n  library_size: The document index reports \"Showing 1 to 10 of 505 entries\" — a 505-document library,\n    gated only by the site's client-side rendering, not by a login.\n- name: Salesforce Security\n  url: https://security.salesforce.com/\n  http_status: 200\n  covers:\n  - security programme\n  - product security\n  - customer guidance\n- name: Salesforce Status\n  url: https://status.salesforce.com/\n  api: https://api.status.salesforce.com/v1/instances/status/preview\n  http_status: 200\n  api_http_status: 200\n  covers:\n  - per-instance live status\n  - release version\n  - maintenance windows\ncertifications:\n- IRAP\n- PCI DSS\n- ACSC Essential 8\n- ENS\nprivacy:\n  url: https://www.salesforce.com/company/privacy/\n  http_status: 200\nlegal:\n  url: https://www.salesforce.com/company/legal/agreements/\n  http_status: 200\ncertifications_note: Only certifications actually observed on the compliance site during this pass are\n\
  \  listed. The site renders its document index client-side, so this is a floor, not the full roster — the\n  library holds 505 documents. Nothing here is inferred from Salesforce's reputation.\ncertifications_observed:\n- name: IRAP\n  source: https://compliance.salesforce.com/en/documents\n- name: PCI DSS\n  source: https://compliance.salesforce.com/en/documents\n- name: ACSC Essential 8\n  source: https://compliance.salesforce.com/en/documents\n- name: ENS\n  source: https://compliance.salesforce.com/ (page text)\n"
source_yaml_url: https://artifacts.apis.io/service-cloud/security/service-cloud-trust-center.yml
summary_line: IRAP, PCI DSS, ACSC Essential 8, ENS
tags:
- Cloud
- CRM
- Customer Service
- Enterprise
- Salesforce
- Support
trust_url: ''
---
