---
api_specs:
- filename: marginalia-search-filters-api-openapi.yml
  format: yaml
  label: Marginalia Search Filters API
  slug: marginalia-search-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginalia-search/openapi/marginalia-search-filters-api-openapi.yml
- filename: marginalia-search-search-api-openapi.yml
  format: yaml
  label: Marginalia Search API
  slug: marginalia-search-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginalia-search/openapi/marginalia-search-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: marginalia-search.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 19:28:51 2027 GMT
  host: marginalia-search.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 19:28:51 2027 GMT
  host: about.marginalia-search.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 19:28:51 2027 GMT
  host: api2.marginalia-search.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Marginalia Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Marginalia Search, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Marginalia Search
provider_slug: marginalia-search
slug: marginalia-search-domain-security
source_filename: marginalia-search-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marginalia-search.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:28:51 2027 GMT\n  hsts: null\n- host: about.marginalia-search.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:28:51 2027 GMT\n  hsts: false\n- host: api2.marginalia-search.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:28:51 2027 GMT\n  hsts: null\ndomains:\n- domain: marginalia-search.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marginalia-search/security/marginalia-search-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Open Source
- Search
- Web Search
- Privacy
---
