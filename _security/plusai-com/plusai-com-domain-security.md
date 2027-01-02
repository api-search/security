---
api_specs:
- filename: plusai-com-files-api-openapi.yml
  format: yaml
  label: Plus AI Files API
  slug: plusai-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-files-api-openapi.yml
- filename: plusai-com-presentation-agent-api-openapi.yml
  format: yaml
  label: Plus AI Presentation Agent API
  slug: plusai-com-presentation-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentation-agent-api-openapi.yml
- filename: plusai-com-presentations-api-openapi.yml
  format: yaml
  label: Plus AI Presentations API
  slug: plusai-com-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plusai-com/openapi/plusai-com-presentations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: plusdocs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Jun 12 15:05:36 2027 GMT
  host: plusai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 12:38:09 2027 GMT
  host: guide.plusai.com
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
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: api.plusdocs.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Plus AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plus AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Plus AI
provider_slug: plusai-com
slug: plusai-com-domain-security
source_filename: plusai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plusai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 15:05:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: guide.plusai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 12:38:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.plusdocs.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: plusai.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: plusdocs.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plusai-com/security/plusai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Presentation
- Productivity
- Slides
- Automation
---
