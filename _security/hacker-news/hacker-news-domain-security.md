---
api_specs:
- filename: hacker-news-items-api-openapi.yml
  format: yaml
  label: Hacker News Items API
  slug: hacker-news-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacker-news/openapi/hacker-news-items-api-openapi.yml
- filename: hacker-news-lists-api-openapi.yml
  format: yaml
  label: Hacker News Lists API
  slug: hacker-news-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacker-news/openapi/hacker-news-lists-api-openapi.yml
- filename: hacker-news-live-api-openapi.yml
  format: yaml
  label: Hacker News Live API
  slug: hacker-news-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacker-news/openapi/hacker-news-live-api-openapi.yml
- filename: hacker-news-users-api-openapi.yml
  format: yaml
  label: Hacker News Users API
  slug: hacker-news-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hacker-news/openapi/hacker-news-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: ycombinator.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: firebaseio.com
  spf: true
hosts:
- cert_expires: Feb 20 08:02:21 2027 GMT
  host: news.ycombinator.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:04:06 2027 GMT
  host: hacker-news.firebaseio.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hacker News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hacker News, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hacker News
provider_slug: hacker-news
slug: hacker-news-domain-security
source_filename: hacker-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: news.ycombinator.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:02:21 2027 GMT\n  hsts: null\n- host: hacker-news.firebaseio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:04:06 2027 GMT\n  hsts: null\ndomains:\n- domain: ycombinator.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: firebaseio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hacker-news/security/hacker-news-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Developer Community
- Technology News
- Y Combinator
- News Aggregator
- Community Discussion
- Startup Ecosystem
---
