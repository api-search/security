---
api_specs:
- filename: xverum-com-companies-api-openapi.yml
  format: yaml
  label: Xverum Companies API
  slug: xverum-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-companies-api-openapi.yml
- filename: xverum-com-lookup-api-openapi.yml
  format: yaml
  label: Xverum Lookup API
  slug: xverum-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-lookup-api-openapi.yml
- filename: xverum-com-profiles-api-openapi.yml
  format: yaml
  label: Xverum Profiles API
  slug: xverum-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-profiles-api-openapi.yml
- filename: xverum-com-search-api-openapi.yml
  format: yaml
  label: Xverum Search API
  slug: xverum-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xverum.com
  spf: true
hosts:
- cert_expires: Jan 14 19:27:43 2027 GMT
  host: xverum.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xverum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xverum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Xverum
provider_slug: xverum-com
slug: xverum-com-domain-security
source_filename: xverum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xverum.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 19:27:43 2027 GMT\n  hsts: false\ndomains:\n- domain: xverum.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xverum-com/security/xverum-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- B2B Data
- Software-as-a-Service
- Artificial Intelligence
- Datasets
- Compliance
---
