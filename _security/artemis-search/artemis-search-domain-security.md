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
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: search-artemis.com
  spf: true
hosts:
- cert_expires: Feb 17 12:12:53 2027 GMT
  host: search-artemis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artemis Search Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artemis Search, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Artemis Search
provider_slug: artemis-search
slug: artemis-search-domain-security
source_filename: artemis-search-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: search-artemis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:12:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: search-artemis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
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
