---
api_specs:
- filename: principality-building-society-atm-api-openapi.yml
  format: yaml
  label: Principality Building Society ATM API
  slug: principality-building-society-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-atm-api-openapi.yml
- filename: principality-building-society-bca-api-openapi.yml
  format: yaml
  label: Principality Building Society BCA API
  slug: principality-building-society-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-bca-api-openapi.yml
- filename: principality-building-society-branch-api-openapi.yml
  format: yaml
  label: Principality Building Society Branch API
  slug: principality-building-society-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-branch-api-openapi.yml
- filename: principality-building-society-ccc-api-openapi.yml
  format: yaml
  label: Principality Building Society CCC API
  slug: principality-building-society-ccc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-ccc-api-openapi.yml
- filename: principality-building-society-pca-api-openapi.yml
  format: yaml
  label: Principality Building Society PCA API
  slug: principality-building-society-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-pca-api-openapi.yml
- filename: principality-building-society-sme-api-openapi.yml
  format: yaml
  label: Principality Building Society SME API
  slug: principality-building-society-sme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/principality-building-society/openapi/principality-building-society-sme-api-openapi.yml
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
  domain: principality.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.principality.co.uk
  hsts: true
  hsts_max_age: 31536000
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
name: Principality Building Society Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Principality Building Society, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Principality Building Society
provider_slug: principality-building-society
slug: principality-building-society-domain-security
source_filename: principality-building-society-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.principality.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.openbanking.org.uk\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: principality.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openbanking.org.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/principality-building-society/security/principality-building-society-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Building Society
- Savings
- Mortgage
- Open Banking
- Open Data
- PSD2
- OBIE
- United Kingdom
- Wales
- Mutual
---
