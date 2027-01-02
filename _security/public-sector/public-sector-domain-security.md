---
api_specs:
- filename: public-sector-collections-api-openapi.yml
  format: yaml
  label: Public Sector Collections API
  slug: public-sector-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-collections-api-openapi.yml
- filename: public-sector-packages-api-openapi.yml
  format: yaml
  label: Public Sector Packages API
  slug: public-sector-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-packages-api-openapi.yml
- filename: public-sector-published-api-openapi.yml
  format: yaml
  label: Public Sector Published API
  slug: public-sector-published-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-published-api-openapi.yml
- filename: public-sector-related-api-openapi.yml
  format: yaml
  label: Public Sector Related API
  slug: public-sector-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-related-api-openapi.yml
- filename: public-sector-search-api-openapi.yml
  format: yaml
  label: Public Sector Search API
  slug: public-sector-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: data.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 14:20:58 2027 GMT
  host: api.data.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:21:06 2027 GMT
  host: www.data.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 18:21:20 2027 GMT
  host: catalog.data.gov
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
name: Public Sector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Public Sector, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Public Sector
provider_slug: public-sector
slug: public-sector-domain-security
source_filename: public-sector-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.data.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 14:20:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.data.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: catalog.data.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:21:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: data.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/public-sector/security/public-sector-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Public Sector
- Government
- Federal
- States
- Local
- Civic Tech
- Open Data
- Regulations
- Procurement
- Open Government
- Topic
---
