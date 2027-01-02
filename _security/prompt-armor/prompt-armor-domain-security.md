---
api_specs:
- filename: prompt-armor-analyze-api-openapi.yml
  format: yaml
  label: PromptArmor Analyze API
  slug: prompt-armor-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompt-armor/openapi/prompt-armor-analyze-api-openapi.yml
- filename: prompt-armor-content-check-api-openapi.yml
  format: yaml
  label: PromptArmor Content Check API
  slug: prompt-armor-content-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompt-armor/openapi/prompt-armor-content-check-api-openapi.yml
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
  domain: promptarmor.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 21 18:59:01 2027 GMT
  host: www.promptarmor.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: promptarmor.readme.io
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
- cert_expires: Feb 28 08:55:44 2027 GMT
  host: api.promptarmor.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PromptArmor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PromptArmor, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PromptArmor
provider_slug: prompt-armor
slug: prompt-armor-domain-security
source_filename: prompt-armor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.promptarmor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:59:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: promptarmor.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.promptarmor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:55:44 2027 GMT\n  hsts: null\ndomains:\n- domain: promptarmor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prompt-armor/security/prompt-armor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Security
- Prompt Injection
- Threat Detection
---
