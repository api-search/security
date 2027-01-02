---
api_specs:
- filename: justblogged-com-api-keys-api-openapi.yml
  format: yaml
  label: JustBlogged API Keys API
  slug: justblogged-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-api-keys-api-openapi.yml
- filename: justblogged-com-blogs-api-openapi.yml
  format: yaml
  label: JustBlogged Blogs API
  slug: justblogged-com-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-blogs-api-openapi.yml
- filename: justblogged-com-collections-api-openapi.yml
  format: yaml
  label: JustBlogged Collections API
  slug: justblogged-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-collections-api-openapi.yml
- filename: justblogged-com-images-api-openapi.yml
  format: yaml
  label: JustBlogged Images API
  slug: justblogged-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-images-api-openapi.yml
- filename: justblogged-com-members-api-openapi.yml
  format: yaml
  label: JustBlogged Members API
  slug: justblogged-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-members-api-openapi.yml
- filename: justblogged-com-pages-api-openapi.yml
  format: yaml
  label: JustBlogged Pages API
  slug: justblogged-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-pages-api-openapi.yml
- filename: justblogged-com-posts-api-openapi.yml
  format: yaml
  label: JustBlogged Posts API
  slug: justblogged-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-posts-api-openapi.yml
- filename: justblogged-com-redirects-api-openapi.yml
  format: yaml
  label: JustBlogged Redirects API
  slug: justblogged-com-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-redirects-api-openapi.yml
- filename: justblogged-com-tags-api-openapi.yml
  format: yaml
  label: JustBlogged Tags API
  slug: justblogged-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-tags-api-openapi.yml
- filename: justblogged-com-themes-api-openapi.yml
  format: yaml
  label: JustBlogged Themes API
  slug: justblogged-com-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justblogged-com/openapi/justblogged-com-themes-api-openapi.yml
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
  domain: justblogged.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 23:41:14 2027 GMT
  host: justblogged.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JustBlogged Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JustBlogged, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: JustBlogged
provider_slug: justblogged-com
slug: justblogged-com-domain-security
source_filename: justblogged-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justblogged.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:41:14 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: justblogged.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justblogged-com/security/justblogged-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blogging
- Platform
- Free
- Custom-Domain
- Software-as-a-Service
---
