---
api_specs:
- filename: roboto-discovery-api-openapi.yml
  format: yaml
  label: Roboto Discovery API
  slug: roboto-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboto/openapi/roboto-discovery-api-openapi.yml
- filename: roboto-markdown-api-openapi.yml
  format: yaml
  label: Roboto Markdown API
  slug: roboto-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboto/openapi/roboto-markdown-api-openapi.yml
- filename: roboto-navigation-api-openapi.yml
  format: yaml
  label: Roboto Navigation API
  slug: roboto-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboto/openapi/roboto-navigation-api-openapi.yml
- filename: roboto-pages-api-openapi.yml
  format: yaml
  label: Roboto Pages API
  slug: roboto-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboto/openapi/roboto-pages-api-openapi.yml
- filename: roboto-search-api-openapi.yml
  format: yaml
  label: Roboto Search API
  slug: roboto-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboto/openapi/roboto-search-api-openapi.yml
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
  domain: roboto.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 05:39:46 2027 GMT
  host: www.roboto.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roboto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roboto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Roboto
provider_slug: roboto
slug: roboto-domain-security
source_filename: roboto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.roboto.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:39:46 2027 GMT\n  hsts: false\ndomains:\n- domain: roboto.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roboto/security/roboto-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Robotics
- Artificial Intelligence
- Analytics
- Platform
---
