---
api_specs:
- filename: danmedia-co-il-agency-api-openapi.yml
  format: yaml
  label: Dan Media Agency API
  slug: danmedia-co-il-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-agency-api-openapi.yml
- filename: danmedia-co-il-content-api-openapi.yml
  format: yaml
  label: Dan Media Content API
  slug: danmedia-co-il-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-content-api-openapi.yml
- filename: danmedia-co-il-inquiries-api-openapi.yml
  format: yaml
  label: Dan Media Inquiries API
  slug: danmedia-co-il-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-inquiries-api-openapi.yml
- filename: danmedia-co-il-jobs-api-openapi.yml
  format: yaml
  label: Dan Media Jobs API
  slug: danmedia-co-il-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-jobs-api-openapi.yml
- filename: danmedia-co-il-meta-api-openapi.yml
  format: yaml
  label: Dan Media Meta API
  slug: danmedia-co-il-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-meta-api-openapi.yml
- filename: danmedia-co-il-nlweb-api-openapi.yml
  format: yaml
  label: Dan Media NL Web API
  slug: danmedia-co-il-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-nlweb-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: danmedia.co.il
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 18 08:57:27 2027 GMT
  host: danmedia.co.il
  hsts: false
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
name: Dan Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dan Media, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dan Media
provider_slug: danmedia-co-il
slug: danmedia-co-il-domain-security
source_filename: danmedia-co-il-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: danmedia.co.il\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:57:27 2027 GMT\n  hsts: false\ndomains:\n- domain: danmedia.co.il\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/danmedia-co-il/security/danmedia-co-il-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Shopify
- E-commerce
- Israel
- Agency
- Select Partner
---
