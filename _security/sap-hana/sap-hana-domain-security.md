---
api_specs:
- filename: sap-hana-alerts-api-openapi.yml
  format: yaml
  label: SAP HANA Alerts API
  slug: sap-hana-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-hana/openapi/sap-hana-alerts-api-openapi.yml
- filename: sap-hana-instance-mappings-api-openapi.yml
  format: yaml
  label: SAP HANA Instance Mappings API
  slug: sap-hana-instance-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-hana/openapi/sap-hana-instance-mappings-api-openapi.yml
- filename: sap-hana-instances-api-openapi.yml
  format: yaml
  label: SAP HANA Instances API
  slug: sap-hana-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-hana/openapi/sap-hana-instances-api-openapi.yml
- filename: sap-hana-metering-api-openapi.yml
  format: yaml
  label: SAP HANA Metering API
  slug: sap-hana-metering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-hana/openapi/sap-hana-metering-api-openapi.yml
- filename: sap-hana-metrics-api-openapi.yml
  format: yaml
  label: SAP HANA Metrics API
  slug: sap-hana-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sap-hana/openapi/sap-hana-metrics-api-openapi.yml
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
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: sap.com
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
- cert_expires: Jun  1 23:59:59 2027 GMT
  host: developers.sap.com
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
name: SAP HANA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAP HANA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SAP HANA
provider_slug: sap-hana
slug: sap-hana-domain-security
source_filename: sap-hana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\n- host: help.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.sap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sap-hana/security/sap-hana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Cloud
- Database
- Enterprise
- In-Memory
---
