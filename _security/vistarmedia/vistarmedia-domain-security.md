---
api_specs:
- filename: vistarmedia-bidders-api-openapi.yml
  format: yaml
  label: Vistar Media Bidders API
  slug: vistarmedia-bidders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-bidders-api-openapi.yml
- filename: vistarmedia-campaigns-api-openapi.yml
  format: yaml
  label: Vistar Media Campaigns API
  slug: vistarmedia-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-campaigns-api-openapi.yml
- filename: vistarmedia-creative-instances-api-openapi.yml
  format: yaml
  label: Vistar Media Creative Instances API
  slug: vistarmedia-creative-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creative-instances-api-openapi.yml
- filename: vistarmedia-flex-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Flex Creatives API
  slug: vistarmedia-flex-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-flex-creatives-api-openapi.yml
- filename: vistarmedia-insertion-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Insertion Orders API
  slug: vistarmedia-insertion-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-insertion-orders-api-openapi.yml
- filename: vistarmedia-line-items-api-openapi.yml
  format: yaml
  label: Vistar Media Line Items API
  slug: vistarmedia-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-line-items-api-openapi.yml
- filename: vistarmedia-orders-api-openapi.yml
  format: yaml
  label: Vistar Media Orders API
  slug: vistarmedia-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-orders-api-openapi.yml
- filename: vistarmedia-publishers-api-openapi.yml
  format: yaml
  label: Vistar Media Publishers API
  slug: vistarmedia-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-publishers-api-openapi.yml
- filename: vistarmedia-seats-api-openapi.yml
  format: yaml
  label: Vistar Media Seats API
  slug: vistarmedia-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-seats-api-openapi.yml
- filename: vistarmedia-targeting-api-openapi.yml
  format: yaml
  label: Vistar Media Targeting API
  slug: vistarmedia-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-targeting-api-openapi.yml
- filename: vistarmedia-venues-api-openapi.yml
  format: yaml
  label: Vistar Media Venues API
  slug: vistarmedia-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-venues-api-openapi.yml
- filename: vistarmedia-advertisers-api-openapi.yml
  format: yaml
  label: Vistar Media Advertisers API
  slug: vistarmedia-advertisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-advertisers-api-openapi.yml
- filename: vistarmedia-creatives-api-openapi.yml
  format: yaml
  label: Vistar Media Creatives API
  slug: vistarmedia-creatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-creatives-api-openapi.yml
- filename: vistarmedia-networks-api-openapi.yml
  format: yaml
  label: Vistar Media Networks API
  slug: vistarmedia-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistarmedia/openapi/vistarmedia-networks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vistarmedia.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 22:19:38 2027 GMT
  host: www.vistarmedia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vistar Media Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vistar Media, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vistar Media
provider_slug: vistarmedia
slug: vistarmedia-domain-security
source_filename: vistarmedia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vistarmedia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:19:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vistarmedia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vistarmedia/security/vistarmedia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Out-of-Home Advertising
- Digital Out Of Home
- Programmatic Advertising
- DSP
- Supply Side Platform
- AdTech
---
