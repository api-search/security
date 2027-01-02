---
api_specs:
- filename: ncr-catalog-api-openapi.yml
  format: yaml
  label: NCR Catalog API
  slug: ncr-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-catalog-api-openapi.yml
- filename: ncr-category-api-openapi.yml
  format: yaml
  label: NCR Category API
  slug: ncr-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-category-api-openapi.yml
- filename: ncr-order-api-openapi.yml
  format: yaml
  label: NCR Order API
  slug: ncr-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-order-api-openapi.yml
- filename: ncr-provisioning-api-openapi.yml
  format: yaml
  label: NCR Provisioning API
  slug: ncr-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-provisioning-api-openapi.yml
- filename: ncr-security-api-openapi.yml
  format: yaml
  label: NCR Security API
  slug: ncr-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-security-api-openapi.yml
- filename: ncr-selling-api-openapi.yml
  format: yaml
  label: NCR Selling API
  slug: ncr-selling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-selling-api-openapi.yml
- filename: ncr-site-api-openapi.yml
  format: yaml
  label: NCR Site API
  slug: ncr-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncr/openapi/ncr-site-api-openapi.yml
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
  domain: ncrvoyix.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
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
  dnssec: false
  dnssec_validated: false
  domain: ncr.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.ncrvoyix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 00:26:50 2027 GMT
  host: developer.ncrvoyix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.ncr.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NCR Voyix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NCR Voyix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NCR Voyix
provider_slug: ncr
slug: ncr-domain-security
source_filename: ncr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ncrvoyix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ncrvoyix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 00:26:50 2027 GMT\n  hsts: false\n- host: api.ncr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ncrvoyix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ncr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ncr/security/ncr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Retail
- Banking
- Point-of-Sale
- Commerce
- Fortune 500
- Hospitality
- NCR
---
