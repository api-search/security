---
api_specs:
- filename: diligencevault-firms-api-openapi.yml
  format: yaml
  label: DiligenceVault Firms API
  slug: diligencevault-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-firms-api-openapi.yml
- filename: diligencevault-get-token-api-openapi.yml
  format: yaml
  label: DiligenceVault Get Token API
  slug: diligencevault-get-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-get-token-api-openapi.yml
- filename: diligencevault-products-download-api-openapi.yml
  format: yaml
  label: DiligenceVault Products Download API
  slug: diligencevault-products-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligencevault/openapi/diligencevault-products-download-api-openapi.yml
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
  domain: diligencevault.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - docusign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azurewebsites.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 21 13:15:14 2027 GMT
  host: diligencevault.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 12 15:35:23 2027 GMT
  host: dev-dv-portal.azurewebsites.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DiligenceVault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DiligenceVault, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DiligenceVault
provider_slug: diligencevault
slug: diligencevault-domain-security
source_filename: diligencevault-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diligencevault.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 21 13:15:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev-dv-portal.azurewebsites.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 15:35:23 2027 GMT\n  hsts: null\ndomains:\n- domain: diligencevault.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azurewebsites.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diligencevault/security/diligencevault-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Fintech
- Due Diligence
- Investment
- Artificial Intelligence
---
