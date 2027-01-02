---
api_specs:
- filename: antismi-media-authentication-api-openapi.yml
  format: yaml
  label: AntiSMI Authentication API
  slug: antismi-media-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-authentication-api-openapi.yml
- filename: antismi-media-digest-api-openapi.yml
  format: yaml
  label: AntiSMI Digest API
  slug: antismi-media-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-digest-api-openapi.yml
- filename: antismi-media-favicon-ico-api-openapi.yml
  format: yaml
  label: AntiSMI Favicon.ico API
  slug: antismi-media-favicon-ico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-favicon-ico-api-openapi.yml
- filename: antismi-media-health-api-openapi.yml
  format: yaml
  label: AntiSMI Health API
  slug: antismi-media-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-health-api-openapi.yml
- filename: antismi-media-icon-png-api-openapi.yml
  format: yaml
  label: AntiSMI Icon.png API
  slug: antismi-media-icon-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-icon-png-api-openapi.yml
- filename: antismi-media-metrics-api-openapi.yml
  format: yaml
  label: AntiSMI Metrics API
  slug: antismi-media-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-metrics-api-openapi.yml
- filename: antismi-media-news-api-openapi.yml
  format: yaml
  label: AntiSMI News API
  slug: antismi-media-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-news-api-openapi.yml
- filename: antismi-media-reference-api-openapi.yml
  format: yaml
  label: AntiSMI Reference API
  slug: antismi-media-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-reference-api-openapi.yml
- filename: antismi-media-russian-news-archive-api-api-openapi.yml
  format: yaml
  label: AntiSMI Russian News Archive API
  slug: antismi-media-russian-news-archive-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antismi-media/openapi/antismi-media-russian-news-archive-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: antismi.media
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 01:53:20 2027 GMT
  host: antismi.media
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 01:53:20 2027 GMT
  host: api.antismi.media
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AntiSMI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AntiSMI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AntiSMI
provider_slug: antismi-media
slug: antismi-media-domain-security
source_filename: antismi-media-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: antismi.media\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:53:20 2027 GMT\n  hsts: false\n- host: api.antismi.media\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 01:53:20 2027 GMT\n  hsts: null\ndomains:\n- domain: antismi.media\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/antismi-media/security/antismi-media-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- News
- Artificial Intelligence
- Search
- Media
- Russian
---
