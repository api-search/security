---
api_specs:
- filename: plusai-files-api-openapi.yml
  format: yaml
  label: PlusAI Files API
  slug: plusai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-files-api-openapi.yml
- filename: plusai-presentation-agent-api-openapi.yml
  format: yaml
  label: PlusAI Presentation Agent API
  slug: plusai-presentation-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-presentation-agent-api-openapi.yml
- filename: plusai-presentations-api-openapi.yml
  format: yaml
  label: PlusAI Presentations API
  slug: plusai-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai/openapi/plusai-presentations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: plusai.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 12 15:05:36 2027 GMT
  host: plusai.com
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
name: PlusAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PlusAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PlusAI
provider_slug: plusai
slug: plusai-domain-security
source_filename: plusai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plusai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 15:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: plusai.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plusai/security/plusai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Presentation
- Slides
- Productivity
- Marketing
- Company
---
