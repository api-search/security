---
api_specs:
- filename: shlink-domains-api-openapi.yml
  format: yaml
  label: Shlink Domains API
  slug: shlink-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-domains-api-openapi.yml
- filename: shlink-integrations-api-openapi.yml
  format: yaml
  label: Shlink Integrations API
  slug: shlink-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-integrations-api-openapi.yml
- filename: shlink-monitoring-api-openapi.yml
  format: yaml
  label: Shlink Monitoring API
  slug: shlink-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-monitoring-api-openapi.yml
- filename: shlink-redirect-rules-api-openapi.yml
  format: yaml
  label: Shlink Redirect rules API
  slug: shlink-redirect-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-redirect-rules-api-openapi.yml
- filename: shlink-short-urls-api-openapi.yml
  format: yaml
  label: Shlink Short URLs API
  slug: shlink-short-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-short-urls-api-openapi.yml
- filename: shlink-tags-api-openapi.yml
  format: yaml
  label: Shlink Tags API
  slug: shlink-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-tags-api-openapi.yml
- filename: shlink-url-shortener-api-openapi.yml
  format: yaml
  label: Shlink URL Shortener API
  slug: shlink-url-shortener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-url-shortener-api-openapi.yml
- filename: shlink-visits-api-openapi.yml
  format: yaml
  label: Shlink Visits API
  slug: shlink-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shlink/openapi/shlink-visits-api-openapi.yml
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
  domain: shlink.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 14 18:25:16 2027 GMT
  host: shlink.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shlink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shlink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Shlink
provider_slug: shlink
slug: shlink-domain-security
source_filename: shlink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shlink.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 18:25:16 2027 GMT\n  hsts: false\ndomains:\n- domain: shlink.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shlink/security/shlink-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- URL Shorteners
- PHP
- Self-Hosted
- Open Source
- REST API
---
