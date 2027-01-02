---
api_specs:
- filename: cloudcheckr-content-api-openapi.yml
  format: yaml
  label: CloudCheckr Content API
  slug: cloudcheckr-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudcheckr/openapi/cloudcheckr-content-api-openapi.yml
- filename: cloudcheckr-iam-api-openapi.yml
  format: yaml
  label: CloudCheckr Iam API
  slug: cloudcheckr-iam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudcheckr/openapi/cloudcheckr-iam-api-openapi.yml
- filename: cloudcheckr-msp-api-openapi.yml
  format: yaml
  label: CloudCheckr Msp API
  slug: cloudcheckr-msp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudcheckr/openapi/cloudcheckr-msp-api-openapi.yml
- filename: cloudcheckr-oidc-api-openapi.yml
  format: yaml
  label: CloudCheckr Oidc API
  slug: cloudcheckr-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudcheckr/openapi/cloudcheckr-oidc-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flexera.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - cisco
  - docusign
  - google
  - miro
  - slack
  - twilio
  - zoom
hosts:
- cert_expires: Dec 31 19:57:12 2026 GMT
  host: www.flexera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 14 23:59:59 2027 GMT
  host: developer.flexera.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 23:59:59 2027 GMT
  host: api.flexera.com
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
name: CloudCheckr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CloudCheckr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CloudCheckr
provider_slug: cloudcheckr
slug: cloudcheckr-domain-security
source_filename: cloudcheckr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flexera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 31 19:57:12 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.flexera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: null\n- host: api.flexera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flexera.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - cisco\n  - docusign\n  - google\n  - miro\n  - slack\n  - twilio\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloudcheckr/security/cloudcheckr-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Cloud Cost Management
- FinOps
- MSP
- Enterprise
- Flexera
---
