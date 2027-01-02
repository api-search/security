---
api_specs:
- filename: douyu-helloworld-v1-greeterservice-api-openapi.yml
  format: yaml
  label: Douyu Helloworld.v1.Greeter Service API
  slug: douyu-helloworld-v1-greeterservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/douyu/openapi/douyu-helloworld-v1-greeterservice-api-openapi.yml
- filename: douyu-project-001-api-openapi.yml
  format: yaml
  label: Douyu Project 001 API
  slug: douyu-project-001-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/douyu/openapi/douyu-project-001-api-openapi.yml
description: ''
domains:
- caa:
  - douyu.com.gccdn.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: douyu.com
  spf: false
hosts:
- cert_expires: Feb 26 02:15:12 2027 GMT
  host: douyu.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Douyu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Douyu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Douyu
provider_slug: douyu
slug: douyu-domain-security
source_filename: douyu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: douyu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 02:15:12 2027 GMT\n  hsts: false\ndomains:\n- domain: douyu.com\n  dnssec: true\n  caa:\n  - douyu.com.gccdn.net.\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/douyu/security/douyu-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Live Streaming
- Gaming
- Entertainment
- Video
- Community
---
