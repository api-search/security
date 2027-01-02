---
api_specs:
- filename: zencoder-accounts-api-openapi.yml
  format: yaml
  label: Zencoder Accounts API
  slug: zencoder-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencoder/openapi/zencoder-accounts-api-openapi.yml
- filename: zencoder-inputs-api-openapi.yml
  format: yaml
  label: Zencoder Inputs API
  slug: zencoder-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencoder/openapi/zencoder-inputs-api-openapi.yml
- filename: zencoder-jobs-api-openapi.yml
  format: yaml
  label: Zencoder Jobs API
  slug: zencoder-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencoder/openapi/zencoder-jobs-api-openapi.yml
- filename: zencoder-outputs-api-openapi.yml
  format: yaml
  label: Zencoder Outputs API
  slug: zencoder-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencoder/openapi/zencoder-outputs-api-openapi.yml
- filename: zencoder-reports-api-openapi.yml
  format: yaml
  label: Zencoder Reports API
  slug: zencoder-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zencoder/openapi/zencoder-reports-api-openapi.yml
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
  domain: zencoder.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brightcove.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
  - zoom
hosts:
- cert_expires: Jun  3 14:50:40 2027 GMT
  host: zencoder.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: zencoder.support.brightcove.com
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
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: app.zencoder.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zencoder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zencoder, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zencoder
provider_slug: zencoder
slug: zencoder-domain-security
source_filename: zencoder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zencoder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 14:50:40 2027 GMT\n  hsts: false\n- host: zencoder.support.brightcove.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: false\n- host: app.zencoder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: zencoder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: brightcove.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zencoder/security/zencoder-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Video
- Video Encoding
- Transcoding
- Media
- Streaming
- Video Processing
- Cloud
- Brightcove
- Captions
- DRM
- HLS
---
