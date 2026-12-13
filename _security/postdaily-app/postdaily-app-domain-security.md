---
api_specs:
- filename: postdaily-app-openapi-generated.yml
  format: yaml
  label: PostDaily API
  slug: postdaily-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postdaily-app/openapi/_ae-authored/postdaily-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postdaily.app
  spf: true
hosts:
- cert_expires: Feb 18 16:47:24 2027 GMT
  host: postdaily.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostDaily Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostDaily, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PostDaily
provider_slug: postdaily-app
slug: postdaily-app-domain-security
source_filename: postdaily-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postdaily.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 16:47:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: postdaily.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postdaily-app/security/postdaily-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Scheduler
- Marketing
- Artificial Intelligence
- United Kingdom
---
