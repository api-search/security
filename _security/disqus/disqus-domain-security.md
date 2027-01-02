---
api_specs:
- filename: disqus-categories-api-openapi.yml
  format: yaml
  label: Disqus Categories API
  slug: disqus-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-categories-api-openapi.yml
- filename: disqus-forums-api-openapi.yml
  format: yaml
  label: Disqus Forums API
  slug: disqus-forums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-forums-api-openapi.yml
- filename: disqus-posts-api-openapi.yml
  format: yaml
  label: Disqus Posts API
  slug: disqus-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-posts-api-openapi.yml
- filename: disqus-threads-api-openapi.yml
  format: yaml
  label: Disqus Threads API
  slug: disqus-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-threads-api-openapi.yml
- filename: disqus-users-api-openapi.yml
  format: yaml
  label: Disqus Users API
  slug: disqus-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disqus/openapi/disqus-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: disqus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - dropbox
  - google
hosts:
- cert_expires: Apr 21 11:01:52 2027 GMT
  host: disqus.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Disqus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Disqus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Disqus
provider_slug: disqus
slug: disqus-domain-security
source_filename: disqus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: disqus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 11:01:52 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: disqus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - dropbox\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/disqus/security/disqus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Comments
- Community
- Discussions
- Publishing
- Audience Engagement
- Social
---
