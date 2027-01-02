---
api_specs:
- filename: postpen-ai-read-api-openapi.yml
  format: yaml
  label: PostPen Read API
  slug: postpen-ai-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-read-api-openapi.yml
- filename: postpen-ai-write-api-openapi.yml
  format: yaml
  label: PostPen Write API
  slug: postpen-ai-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postpen-ai/openapi/postpen-ai-write-api-openapi.yml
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
  domain: postpen.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 10:31:14 2027 GMT
  host: postpen.ai
  hsts: true
  hsts_max_age: 86400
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
- cert_expires: Feb  3 07:53:28 2027 GMT
  host: pdb.postpen.ai
  hsts: null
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
name: PostPen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostPen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PostPen
provider_slug: postpen-ai
slug: postpen-ai-domain-security
source_filename: postpen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postpen.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:31:14 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: pdb.postpen.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:53:28 2027 GMT\n  hsts: null\ndomains:\n- domain: postpen.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postpen-ai/security/postpen-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Artificial Intelligence
- Scheduling
- Automation
- Marketing
---
