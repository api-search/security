---
api_specs:
- filename: mediastack-news-api-openapi.yml
  format: yaml
  label: Mediastack News API
  slug: mediastack-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediastack/openapi/mediastack-news-api-openapi.yml
- filename: mediastack-sources-api-openapi.yml
  format: yaml
  label: Mediastack Sources API
  slug: mediastack-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mediastack/openapi/mediastack-sources-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: mediastack.com
  spf: true
hosts:
- cert_expires: Feb 13 07:38:19 2027 GMT
  host: mediastack.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 13 07:38:19 2027 GMT
  host: api.mediastack.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mediastack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mediastack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mediastack
provider_slug: mediastack
slug: mediastack-domain-security
source_filename: mediastack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mediastack.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:38:19 2027 GMT\n  hsts: false\n- host: api.mediastack.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:38:19 2027 GMT\n  hsts: null\ndomains:\n- domain: mediastack.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mediastack/security/mediastack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- News
- News Aggregation
- Media
- APILayer
- Public APIs
---
