---
api_specs:
- filename: spaceflight-news-articles-api-openapi.yml
  format: yaml
  label: Spaceflight News Articles API
  slug: spaceflight-news-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceflight-news/openapi/spaceflight-news-articles-api-openapi.yml
- filename: spaceflight-news-blogs-api-openapi.yml
  format: yaml
  label: Spaceflight News Blogs API
  slug: spaceflight-news-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceflight-news/openapi/spaceflight-news-blogs-api-openapi.yml
- filename: spaceflight-news-info-api-openapi.yml
  format: yaml
  label: Spaceflight News Info API
  slug: spaceflight-news-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceflight-news/openapi/spaceflight-news-info-api-openapi.yml
- filename: spaceflight-news-reports-api-openapi.yml
  format: yaml
  label: Spaceflight News Reports API
  slug: spaceflight-news-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spaceflight-news/openapi/spaceflight-news-reports-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: spaceflightnewsapi.net
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: thespacedevs.com
  spf: true
hosts:
- cert_expires: Feb 15 01:06:29 2027 GMT
  host: spaceflightnewsapi.net
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:19:39 2027 GMT
  host: thespacedevs.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:19:39 2027 GMT
  host: ll.thespacedevs.com
  hsts: true
  hsts_max_age: 300
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spaceflight News Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spaceflight News, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Spaceflight News
provider_slug: spaceflight-news
slug: spaceflight-news-domain-security
source_filename: spaceflight-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spaceflightnewsapi.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 01:06:29 2027 GMT\n  hsts: false\n- host: thespacedevs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:19:39 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: ll.thespacedevs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:19:39 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: spaceflightnewsapi.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: thespacedevs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spaceflight-news/security/spaceflight-news-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Space
- Spaceflight
- Aerospace
- Open Source
- Launches
- Public APIs
---
