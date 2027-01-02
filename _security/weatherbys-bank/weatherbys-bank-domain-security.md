---
api_specs:
- filename: weatherbys-bank-atm-api-openapi.yml
  format: yaml
  label: Weatherbys Bank ATM API
  slug: weatherbys-bank-atm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherbys-bank/openapi/weatherbys-bank-atm-api-openapi.yml
- filename: weatherbys-bank-bca-api-openapi.yml
  format: yaml
  label: Weatherbys Bank BCA API
  slug: weatherbys-bank-bca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherbys-bank/openapi/weatherbys-bank-bca-api-openapi.yml
- filename: weatherbys-bank-branch-api-openapi.yml
  format: yaml
  label: Weatherbys Bank Branch API
  slug: weatherbys-bank-branch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherbys-bank/openapi/weatherbys-bank-branch-api-openapi.yml
- filename: weatherbys-bank-pca-api-openapi.yml
  format: yaml
  label: Weatherbys Bank PCA API
  slug: weatherbys-bank-pca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherbys-bank/openapi/weatherbys-bank-pca-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: weatherbys.bank
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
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
- cert_expires: Jan 22 11:16:23 2027 GMT
  host: www.weatherbys.bank
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.openbanking.org.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: openbanking.weatherbysbank.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Weatherbys Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weatherbys Bank, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Weatherbys Bank
provider_slug: weatherbys-bank
slug: weatherbys-bank-domain-security
source_filename: weatherbys-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.weatherbys.bank\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:16:23 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: www.openbanking.org.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: openbanking.weatherbysbank.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: weatherbys.bank\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: openbanking.org.uk\n  dnssec:\
  \ true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weatherbys-bank/security/weatherbys-bank-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Open Banking
- PSD2
- OBIE
- United Kingdom
- Payments
- Account Information
- Private Banking
---
