---
api_specs:
- filename: tasteray-com-explain-api-openapi.yml
  format: yaml
  label: TasteRay Explain API
  slug: tasteray-com-explain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasteray-com/openapi/tasteray-com-explain-api-openapi.yml
- filename: tasteray-com-recommend-api-openapi.yml
  format: yaml
  label: TasteRay Recommend API
  slug: tasteray-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tasteray-com/openapi/tasteray-com-recommend-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tasteray.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
hosts:
- cert_expires: Feb  8 13:56:26 2027 GMT
  host: www.tasteray.com
  hsts: false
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
- cert_expires: Jan 25 05:20:41 2027 GMT
  host: api.tasteray.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TasteRay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TasteRay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TasteRay
provider_slug: tasteray-com
slug: tasteray-com-domain-security
source_filename: tasteray-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tasteray.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:56:26 2027 GMT\n  hsts: false\n- host: api.tasteray.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 05:20:41 2027 GMT\n  hsts: false\ndomains:\n- domain: tasteray.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tasteray-com/security/tasteray-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Recommendations
- Entertainment
---
