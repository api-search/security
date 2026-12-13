---
api_specs:
- filename: post-mesh-com-analytics-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Analytics API
  slug: post-mesh-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-analytics-api-openapi.yml
- filename: post-mesh-com-connections-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Connections API
  slug: post-mesh-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-connections-api-openapi.yml
- filename: post-mesh-com-media-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Media API
  slug: post-mesh-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-media-api-openapi.yml
- filename: post-mesh-com-posts-api-openapi.yml
  format: yaml
  label: 株式会社キャリースルー Posts API
  slug: post-mesh-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-mesh-com/openapi/post-mesh-com-posts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: post-mesh.com
  spf: true
hosts:
- cert_expires: Feb 10 18:47:08 2027 GMT
  host: post-mesh.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 株式会社キャリースルー Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 株式会社キャリースルー, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 株式会社キャリースルー
provider_slug: post-mesh-com
slug: post-mesh-com-domain-security
source_filename: post-mesh-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: post-mesh.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:47:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: post-mesh.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/post-mesh-com/security/post-mesh-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SNS
- Artificial Intelligence
---
