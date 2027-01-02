---
api_specs:
- filename: hcp-apps-api-openapi.yml
  format: yaml
  label: HashiCorp Cloud Platform Apps API
  slug: hcp-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcp/openapi/hcp-apps-api-openapi.yml
- filename: hcp-gateway-api-openapi.yml
  format: yaml
  label: HashiCorp Cloud Platform Gateway API
  slug: hcp-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcp/openapi/hcp-gateway-api-openapi.yml
- filename: hcp-integrations-api-openapi.yml
  format: yaml
  label: HashiCorp Cloud Platform Integrations API
  slug: hcp-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcp/openapi/hcp-integrations-api-openapi.yml
- filename: hcp-secrets-api-openapi.yml
  format: yaml
  label: HashiCorp Cloud Platform Secrets API
  slug: hcp-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcp/openapi/hcp-secrets-api-openapi.yml
- filename: hcp-sync-api-openapi.yml
  format: yaml
  label: HashiCorp Cloud Platform Sync API
  slug: hcp-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcp/openapi/hcp-sync-api-openapi.yml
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
  domain: hashicorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - stripe
  - twilio
hosts:
- cert_expires: Feb 25 11:15:59 2027 GMT
  host: cloud.hashicorp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 09:36:01 2027 GMT
  host: developer.hashicorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.cloud.hashicorp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HashiCorp Cloud Platform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HashiCorp Cloud Platform, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HashiCorp Cloud Platform
provider_slug: hcp
slug: hcp-domain-security
source_filename: hcp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cloud.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:15:59 2027 GMT\n  hsts: null\n- host: developer.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.cloud.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hashicorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hcp/security/hcp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Infrastructure
- DevOps
- Secrets Management
- Service Networking
- Fortune 1000
---
