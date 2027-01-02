---
api_specs:
- filename: halifax-atm-api-openapi.yml
  format: yaml
  label: Halifax ATM API
  slug: halifax-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-atm-api-openapi.yml
- filename: halifax-bca-api-openapi.yml
  format: yaml
  label: Halifax BCA API
  slug: halifax-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-bca-api-openapi.yml
- filename: halifax-branch-api-openapi.yml
  format: yaml
  label: Halifax Branch API
  slug: halifax-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-branch-api-openapi.yml
- filename: halifax-ccc-api-openapi.yml
  format: yaml
  label: Halifax CCC API
  slug: halifax-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-ccc-api-openapi.yml
- filename: halifax-pca-api-openapi.yml
  format: yaml
  label: Halifax PCA API
  slug: halifax-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-pca-api-openapi.yml
- filename: halifax-sme-api-openapi.yml
  format: yaml
  label: Halifax SME API
  slug: halifax-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halifax/openapi/halifax-sme-api-openapi.yml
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
  domain: halifax.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - webex
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lloydsbanking.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: www.halifax.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: developer.lloydsbanking.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.halifax.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Halifax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Halifax, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Halifax
provider_slug: halifax
slug: halifax-domain-security
source_filename: halifax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.halifax.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.lloydsbanking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: null\n- host: api.halifax.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: halifax.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lloydsbanking.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/halifax/security/halifax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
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
- Open Data
---
