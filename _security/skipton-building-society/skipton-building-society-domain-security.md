---
api_specs:
- filename: skipton-building-society-atm-api-openapi.yml
  format: yaml
  label: Skipton Building Society ATM API
  slug: skipton-building-society-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-atm-api-openapi.yml
- filename: skipton-building-society-bca-api-openapi.yml
  format: yaml
  label: Skipton Building Society BCA API
  slug: skipton-building-society-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-bca-api-openapi.yml
- filename: skipton-building-society-branch-api-openapi.yml
  format: yaml
  label: Skipton Building Society Branch API
  slug: skipton-building-society-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-branch-api-openapi.yml
- filename: skipton-building-society-ccc-api-openapi.yml
  format: yaml
  label: Skipton Building Society CCC API
  slug: skipton-building-society-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-ccc-api-openapi.yml
- filename: skipton-building-society-pca-api-openapi.yml
  format: yaml
  label: Skipton Building Society PCA API
  slug: skipton-building-society-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-pca-api-openapi.yml
- filename: skipton-building-society-sme-api-openapi.yml
  format: yaml
  label: Skipton Building Society SME API
  slug: skipton-building-society-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skipton-building-society/openapi/skipton-building-society-sme-api-openapi.yml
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
  domain: skipton.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: openbanking.org.uk
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - miro
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: www.skipton.co.uk
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.openbanking.org.uk
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Skipton Building Society Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skipton Building Society, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skipton Building Society
provider_slug: skipton-building-society
slug: skipton-building-society-domain-security
source_filename: skipton-building-society-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skipton.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.openbanking.org.uk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: skipton.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openbanking.org.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skipton-building-society/security/skipton-building-society-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Building Society
- Open Banking
- PSD2
- OBIE
- United Kingdom
- Mortgage
- Savings
- Account Information
- Payments
---
