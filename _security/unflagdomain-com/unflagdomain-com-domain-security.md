---
api_specs:
- filename: unflagdomain-com-scan-api-openapi.yml
  format: yaml
  label: unflagdomain Scan API
  slug: unflagdomain-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-scan-api-openapi.yml
- filename: unflagdomain-com-service-api-openapi.yml
  format: yaml
  label: unflagdomain Service API
  slug: unflagdomain-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-service-api-openapi.yml
- filename: unflagdomain-com-stats-api-openapi.yml
  format: yaml
  label: unflagdomain Stats API
  slug: unflagdomain-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unflagdomain-com/openapi/unflagdomain-com-stats-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: unflagdomain.com
  spf: true
hosts:
- cert_expires: Feb 20 19:15:32 2027 GMT
  host: unflagdomain.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: unflagdomain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for unflagdomain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: unflagdomain
provider_slug: unflagdomain-com
slug: unflagdomain-com-domain-security
source_filename: unflagdomain-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unflagdomain.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:15:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unflagdomain.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unflagdomain-com/security/unflagdomain-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blacklist
- Domain
- Security
- delisting
- Removal
---
