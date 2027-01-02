---
api_specs:
- filename: swisstopo-layers-api-openapi.yml
  format: yaml
  label: swisstopo Layers API
  slug: swisstopo-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisstopo/openapi/swisstopo-layers-api-openapi.yml
- filename: swisstopo-vocabularies-api-openapi.yml
  format: yaml
  label: swisstopo Vocabularies API
  slug: swisstopo-vocabularies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisstopo/openapi/swisstopo-vocabularies-api-openapi.yml
- filename: swisstopo-wms-api-openapi.yml
  format: yaml
  label: swisstopo WMS API
  slug: swisstopo-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisstopo/openapi/swisstopo-wms-api-openapi.yml
- filename: swisstopo-wmts-api-openapi.yml
  format: yaml
  label: swisstopo WMTS API
  slug: swisstopo-wmts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swisstopo/openapi/swisstopo-wmts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "certainly.com"
  - 0 iodef "mailto:hostmaster@admin.ch"
  - 0 issue "digicert.com"
  - 0 issue "comodoca.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: admin.ch
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swissgeol.ch
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun  8 12:41:11 2027 GMT
  host: www.swisstopo.admin.ch
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: webmap-api.swissgeol.ch
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: int-webmap-api.swissgeol.ch
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: swisstopo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for swisstopo, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: swisstopo
provider_slug: swisstopo
slug: swisstopo-domain-security
source_filename: swisstopo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swisstopo.admin.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 12:41:11 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: webmap-api.swissgeol.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\n- host: int-webmap-api.swissgeol.ch\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: admin.ch\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"certainly.com\"\n  - 0 iodef \"mailto:hostmaster@admin.ch\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: swissgeol.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swisstopo/security/swisstopo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Geodata
- Government
- Switzerland
- Mapping
- Open Data
---
