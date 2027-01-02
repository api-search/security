---
api_specs:
- filename: repuso-com-connection-api-openapi.yml
  format: yaml
  label: Repuso Connection API
  slug: repuso-com-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-connection-api-openapi.yml
- filename: repuso-com-profiles-api-openapi.yml
  format: yaml
  label: Repuso Profiles API
  slug: repuso-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-profiles-api-openapi.yml
- filename: repuso-com-properties-api-openapi.yml
  format: yaml
  label: Repuso Properties API
  slug: repuso-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-properties-api-openapi.yml
- filename: repuso-com-reports-api-openapi.yml
  format: yaml
  label: Repuso Reports API
  slug: repuso-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reports-api-openapi.yml
- filename: repuso-com-reviews-api-openapi.yml
  format: yaml
  label: Repuso Reviews API
  slug: repuso-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reviews-api-openapi.yml
- filename: repuso-com-webhooks-api-openapi.yml
  format: yaml
  label: Repuso Webhooks API
  slug: repuso-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: repuso.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: repuso.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 03:29:56 2027 GMT
  host: api.repuso.com
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Repuso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Repuso, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Repuso
provider_slug: repuso-com
slug: repuso-com-domain-security
source_filename: repuso-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repuso.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.repuso.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:29:56 2027 GMT\n  hsts: null\ndomains:\n- domain: repuso.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repuso-com/security/repuso-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Reputation
- Reviews
- Widgets
---
