---
api_specs:
- filename: maastricht-harvesting-api-openapi.yml
  format: yaml
  label: Maastricht University Harvesting API
  slug: maastricht-harvesting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maastricht/openapi/maastricht-harvesting-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: maastrichtuniversity.nl
  spf: true
hosts:
- cert_expires: Feb 14 08:22:45 2027 GMT
  host: www.maastrichtuniversity.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun  4 12:32:48 2027 GMT
  host: login.maastrichtuniversity.nl
  hsts: null
  https: true
  tls_version: TLSv1.2
- cert_expires: Mar 19 06:13:05 2027 GMT
  host: gitlab.maastrichtuniversity.nl
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Maastricht University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maastricht University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Maastricht University
provider_slug: maastricht
slug: maastricht-domain-security
source_filename: maastricht-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maastrichtuniversity.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:22:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: login.maastrichtuniversity.nl\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  4 12:32:48 2027 GMT\n  hsts: null\n- host: gitlab.maastrichtuniversity.nl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 06:13:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: maastrichtuniversity.nl\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maastricht/security/maastricht-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Netherlands
- Europe
- Research Data
- Research Repository
- Identity Federation
- OAI-PMH
- Open Access
- Public Research University
---
