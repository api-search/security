---
api_specs:
- filename: valossa-com-jobs-api-openapi.yml
  format: yaml
  label: Valossa Jobs API
  slug: valossa-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valossa-com/openapi/valossa-com-jobs-api-openapi.yml
- filename: valossa-com-uploads-api-openapi.yml
  format: yaml
  label: Valossa Uploads API
  slug: valossa-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valossa-com/openapi/valossa-com-uploads-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: valossa.com
  spf: true
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: valossa.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Valossa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valossa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Valossa
provider_slug: valossa-com
slug: valossa-com-domain-security
source_filename: valossa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valossa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: valossa.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valossa-com/security/valossa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Analytics
- Media
---
