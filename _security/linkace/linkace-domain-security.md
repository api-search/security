---
api_specs:
- filename: linkace-openapi.yml
  format: yaml
  label: LinkAce API
  slug: linkace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-openapi.yml
- filename: linkace-bulk-api-openapi.yml
  format: yaml
  label: LinkAce Bulk API
  slug: linkace-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-bulk-api-openapi.yml
- filename: linkace-general-api-openapi.yml
  format: yaml
  label: LinkAce General API
  slug: linkace-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-general-api-openapi.yml
- filename: linkace-links-api-openapi.yml
  format: yaml
  label: LinkAce Links API
  slug: linkace-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-links-api-openapi.yml
- filename: linkace-lists-api-openapi.yml
  format: yaml
  label: LinkAce Lists API
  slug: linkace-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-lists-api-openapi.yml
- filename: linkace-notes-api-openapi.yml
  format: yaml
  label: LinkAce Notes API
  slug: linkace-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-notes-api-openapi.yml
- filename: linkace-search-api-openapi.yml
  format: yaml
  label: LinkAce Search API
  slug: linkace-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-search-api-openapi.yml
- filename: linkace-tags-api-openapi.yml
  format: yaml
  label: LinkAce Tags API
  slug: linkace-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-tags-api-openapi.yml
- filename: linkace-trash-api-openapi.yml
  format: yaml
  label: LinkAce Trash API
  slug: linkace-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-trash-api-openapi.yml
- filename: linkace-linkace-api-api-openapi.yml
  format: yaml
  label: LinkAce LinkAce API
  slug: linkace-linkace-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkace/openapi/linkace-linkace-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: linkace.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 10:26:44 2027 GMT
  host: www.linkace.org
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
- cert_expires: Feb 25 20:17:19 2027 GMT
  host: demo.linkace.org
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LinkAce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinkAce, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: LinkAce
provider_slug: linkace
slug: linkace-domain-security
source_filename: linkace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.linkace.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:26:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: demo.linkace.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:17:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: linkace.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linkace/security/linkace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Open Source
- Bookmarking
- Self-Hosted
---
