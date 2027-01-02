---
api_specs:
- filename: bright-mls-auth-api-openapi.yml
  format: yaml
  label: Bright MLS Auth API
  slug: bright-mls-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-auth-api-openapi.yml
- filename: bright-mls-listing-api-openapi.yml
  format: yaml
  label: Bright MLS Listing API
  slug: bright-mls-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-listing-api-openapi.yml
- filename: bright-mls-manifests-api-openapi.yml
  format: yaml
  label: Bright MLS Manifests API
  slug: bright-mls-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-manifests-api-openapi.yml
- filename: bright-mls-user-api-openapi.yml
  format: yaml
  label: Bright MLS User API
  slug: bright-mls-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-user-api-openapi.yml
- filename: bright-mls-data-hub-api-openapi.yml
  format: yaml
  label: Bright MLS Data Hub API
  slug: bright-mls-data-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bright-mls/openapi/bright-mls-data-hub-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brightmls.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.brightmls.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 12:17:26 2027 GMT
  host: developer.brightmls.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: bright-reso.brightmls.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bright MLS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bright MLS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bright MLS
provider_slug: bright-mls
slug: bright-mls-domain-security
source_filename: bright-mls-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brightmls.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: developer.brightmls.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:17:26 2027 GMT\n  hsts: false\n- host: bright-reso.brightmls.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: brightmls.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bright-mls/security/bright-mls-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Real Estate
- MLS
- RESO
- OData
- Listings
- Property Data
---
