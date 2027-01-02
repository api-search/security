---
api_specs:
- filename: aib-group-uk-atm-api-openapi.yml
  format: yaml
  label: AIB Group (UK) ATM API
  slug: aib-group-uk-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-atm-api-openapi.yml
- filename: aib-group-uk-bca-api-openapi.yml
  format: yaml
  label: AIB Group (UK) BCA API
  slug: aib-group-uk-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-bca-api-openapi.yml
- filename: aib-group-uk-branch-api-openapi.yml
  format: yaml
  label: AIB Group (UK) Branch API
  slug: aib-group-uk-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-branch-api-openapi.yml
- filename: aib-group-uk-ccc-api-openapi.yml
  format: yaml
  label: AIB Group (UK) CCC API
  slug: aib-group-uk-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-ccc-api-openapi.yml
- filename: aib-group-uk-pca-api-openapi.yml
  format: yaml
  label: AIB Group (UK) PCA API
  slug: aib-group-uk-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-pca-api-openapi.yml
- filename: aib-group-uk-sme-api-openapi.yml
  format: yaml
  label: AIB Group (UK) SME API
  slug: aib-group-uk-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aib-group-uk/openapi/aib-group-uk-sme-api-openapi.yml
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
  domain: aibgb.co.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.aibgb.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: developer.aibgb.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: openapi.aibgb.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AIB Group (UK) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIB Group (UK), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AIB Group (UK)
provider_slug: aib-group-uk
slug: aib-group-uk-domain-security
source_filename: aib-group-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aibgb.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\n- host: developer.aibgb.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: false\n- host: openapi.aibgb.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aibgb.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aib-group-uk/security/aib-group-uk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Financial Services
- Banking
- Open Banking
- PSD2
- OBIE
- CMA9
- United Kingdom
- Payments
- Account Information
- Confirmation of Funds
- Northern Ireland
---
