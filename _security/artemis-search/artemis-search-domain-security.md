---
api_specs:
- filename: artemis-search-openapi-generated.yml
  format: yaml
  label: Artemis Search API
  slug: artemis-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artemis-search/openapi/_ae-authored/artemis-search-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: search-artemis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 17 12:12:53 2027 GMT
  host: search-artemis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 18:24:27 2027 GMT
  host: docs.search-artemis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.search-artemis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Artemis Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artemis Search, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Artemis Search
provider_slug: artemis-search
slug: artemis-search-domain-security
source_filename: artemis-search-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: search-artemis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:12:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.search-artemis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:24:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.search-artemis.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: search-artemis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/artemis-search/security/artemis-search-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Search
- Artificial Intelligence
- Sales Prospecting
- Lead Generation
- Semantic Search
---
