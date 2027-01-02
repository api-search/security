---
api_specs:
- filename: aritma-accounts-api-openapi.yml
  format: yaml
  label: Aritma Accounts API
  slug: aritma-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-accounts-api-openapi.yml
- filename: aritma-aritma-api-api-openapi.yml
  format: yaml
  label: Aritma Aritma API
  slug: aritma-aritma-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-aritma-api-api-openapi.yml
- filename: aritma-banks-api-openapi.yml
  format: yaml
  label: Aritma Banks API
  slug: aritma-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-banks-api-openapi.yml
- filename: aritma-bulk-payments-api-openapi.yml
  format: yaml
  label: Aritma Bulk Payments API
  slug: aritma-bulk-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-bulk-payments-api-openapi.yml
- filename: aritma-companies-api-openapi.yml
  format: yaml
  label: Aritma Companies API
  slug: aritma-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-companies-api-openapi.yml
- filename: aritma-consents-api-openapi.yml
  format: yaml
  label: Aritma Consents API
  slug: aritma-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-consents-api-openapi.yml
- filename: aritma-events-api-openapi.yml
  format: yaml
  label: Aritma Events API
  slug: aritma-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-events-api-openapi.yml
- filename: aritma-mock-api-openapi.yml
  format: yaml
  label: Aritma Mock API
  slug: aritma-mock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aritma/openapi/aritma-mock-api-openapi.yml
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
  domain: aritma.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - slack
- bimi: false
  caa:
  - 0 iodef "mailto:ops@zdata.no"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "buypass.no"
  - 0 issue "buypass.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zdata.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  9 22:34:08 2027 GMT
  host: aritma.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 02:05:08 2027 GMT
  host: developer.aritma.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 10:36:02 2027 GMT
  host: bankservice.zdata.no
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aritma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aritma, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aritma
provider_slug: aritma
slug: aritma-domain-security
source_filename: aritma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aritma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:34:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.aritma.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 02:05:08 2027 GMT\n  hsts: false\n- host: bankservice.zdata.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:36:02 2027 GMT\n  hsts: null\ndomains:\n- domain: aritma.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: zdata.no\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:ops@zdata.no\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"buypass.no\"\n  - 0 issue \"buypass.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aritma/security/aritma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Finance
- Automation
- B2B
- Payments
---
