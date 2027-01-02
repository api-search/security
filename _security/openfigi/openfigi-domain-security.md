---
api_specs:
- filename: openfigi-filter-api-openapi.yml
  format: yaml
  label: OpenFIGI Filter API
  slug: openfigi-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfigi/openapi/openfigi-filter-api-openapi.yml
- filename: openfigi-mapping-api-openapi.yml
  format: yaml
  label: OpenFIGI Mapping API
  slug: openfigi-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfigi/openapi/openfigi-mapping-api-openapi.yml
- filename: openfigi-search-api-openapi.yml
  format: yaml
  label: OpenFIGI Search API
  slug: openfigi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openfigi/openapi/openfigi-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:reportvuln@bloomberg.net"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openfigi.com
  mta_sts: false
  mx: 8
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: www.openfigi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: api.openfigi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenFIGI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenFIGI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenFIGI
provider_slug: openfigi
slug: openfigi-domain-security
source_filename: openfigi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openfigi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.openfigi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: openfigi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:reportvuln@bloomberg.net\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: none\n  txt_verifications: []\n  mx: 8\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openfigi/security/openfigi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Instruments
---
