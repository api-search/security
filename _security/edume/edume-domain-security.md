---
api_specs:
- filename: edume-contents-api-openapi.yml
  format: yaml
  label: EduMe Contents API
  slug: edume-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-contents-api-openapi.yml
- filename: edume-groups-and-teams-api-openapi.yml
  format: yaml
  label: EduMe Groups and Teams API
  slug: edume-groups-and-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-groups-and-teams-api-openapi.yml
- filename: edume-seamless-links-api-openapi.yml
  format: yaml
  label: EduMe Seamless Links API
  slug: edume-seamless-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-seamless-links-api-openapi.yml
- filename: edume-stats-api-openapi.yml
  format: yaml
  label: EduMe Stats API
  slug: edume-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-stats-api-openapi.yml
- filename: edume-status-api-openapi.yml
  format: yaml
  label: EduMe Status API
  slug: edume-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-status-api-openapi.yml
- filename: edume-tags-api-openapi.yml
  format: yaml
  label: EduMe Tags API
  slug: edume-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-tags-api-openapi.yml
- filename: edume-users-api-openapi.yml
  format: yaml
  label: EduMe Users API
  slug: edume-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: edume.com
  spf: true
hosts:
- cert_expires: Jan 24 07:29:03 2027 GMT
  host: www.edume.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EduMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EduMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EduMe
provider_slug: edume
slug: edume-domain-security
source_filename: edume-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.edume.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:29:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: edume.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edume/security/edume-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Learning
- Mobile
- Training
- Workforce
---
