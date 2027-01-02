---
api_specs:
- filename: sap-integration-suite-api-products-api-openapi.yml
  format: yaml
  label: SAP Integration Suite API Products API
  slug: sap-integration-suite-api-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-api-products-api-openapi.yml
- filename: sap-integration-suite-api-proxies-api-openapi.yml
  format: yaml
  label: SAP Integration Suite API Proxies API
  slug: sap-integration-suite-api-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-api-proxies-api-openapi.yml
- filename: sap-integration-suite-applications-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Applications API
  slug: sap-integration-suite-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-applications-api-openapi.yml
- filename: sap-integration-suite-developers-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Developers API
  slug: sap-integration-suite-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-developers-api-openapi.yml
- filename: sap-integration-suite-integration-flows-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Integration Flows API
  slug: sap-integration-suite-integration-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-integration-flows-api-openapi.yml
- filename: sap-integration-suite-integration-packages-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Integration Packages API
  slug: sap-integration-suite-integration-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-integration-packages-api-openapi.yml
- filename: sap-integration-suite-key-value-maps-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Key Value Maps API
  slug: sap-integration-suite-key-value-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-key-value-maps-api-openapi.yml
- filename: sap-integration-suite-message-processing-logs-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Message Processing Logs API
  slug: sap-integration-suite-message-processing-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-message-processing-logs-api-openapi.yml
- filename: sap-integration-suite-runtime-artifacts-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Runtime Artifacts API
  slug: sap-integration-suite-runtime-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-runtime-artifacts-api-openapi.yml
- filename: sap-integration-suite-service-endpoints-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Service Endpoints API
  slug: sap-integration-suite-service-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-service-endpoints-api-openapi.yml
- filename: sap-integration-suite-variables-api-openapi.yml
  format: yaml
  label: SAP Integration Suite Variables API
  slug: sap-integration-suite-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-integration-suite/openapi/sap-integration-suite-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sap.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: api.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: www.sap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 13 23:59:59 2027 GMT
  host: help.sap.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SAP Integration Suite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAP Integration Suite, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SAP Integration Suite
provider_slug: sap-integration-suite
slug: sap-integration-suite-domain-security
source_filename: sap-integration-suite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: null\n- host: www.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: null\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sap-integration-suite/security/sap-integration-suite-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Management
- Cloud Integration
- Enterprise Integration
- Event Mesh
- iPaaS
- SAP
- SAP BTP
---
