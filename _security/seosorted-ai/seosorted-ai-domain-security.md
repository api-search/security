---
api_specs:
- filename: seosorted-ai-openapi-generated.yml
  format: yaml
  label: SEOsorted API
  slug: seosorted-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seosorted-ai/openapi/_ae-authored/seosorted-ai-openapi-generated.yml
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
  domain: seosorted.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  6 08:12:09 2027 GMT
  host: seosorted.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:52:34 2027 GMT
  host: docs.seosorted.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SEOsorted Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SEOsorted, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SEOsorted
provider_slug: seosorted-ai
slug: seosorted-ai-domain-security
source_filename: seosorted-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seosorted.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 08:12:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.seosorted.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:52:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seosorted.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seosorted-ai/security/seosorted-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI SEO
- CMS Publishing
- SEO Tools
- Startup Tools
- Agency Tools
---
