---
api_specs:
- filename: tofubofu-com-openapi-generated.yml
  format: yaml
  label: TofuBofu API
  slug: tofubofu-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tofubofu-com/openapi/_ae-authored/tofubofu-com-openapi-generated.yml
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
  domain: tofubofu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Mar  3 15:01:32 2027 GMT
  host: tofubofu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TofuBofu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TofuBofu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TofuBofu
provider_slug: tofubofu-com
slug: tofubofu-com-domain-security
source_filename: tofubofu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tofubofu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 15:01:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tofubofu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tofubofu-com/security/tofubofu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Visibility
- B2B SaaS
- Marketing Analytics
- SEO
---
