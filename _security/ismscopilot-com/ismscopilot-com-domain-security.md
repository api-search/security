---
api_specs:
- filename: ismscopilot-com-docs-api-openapi.yml
  format: yaml
  label: ISMS Copilot Docs API
  slug: ismscopilot-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismscopilot-com/openapi/ismscopilot-com-docs-api-openapi.yml
- filename: ismscopilot-com-public-feeds-api-openapi.yml
  format: yaml
  label: ISMS Copilot Public Feeds API
  slug: ismscopilot-com-public-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ismscopilot-com/openapi/ismscopilot-com-public-feeds-api-openapi.yml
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
  dnssec_validated: true
  domain: ismscopilot.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  1 17:34:09 2027 GMT
  host: ismscopilot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 12:55:19 2027 GMT
  host: www.ismscopilot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 01:43:29 2027 GMT
  host: docs.ismscopilot.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ISMS Copilot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ISMS Copilot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ISMS Copilot
provider_slug: ismscopilot-com
slug: ismscopilot-com-domain-security
source_filename: ismscopilot-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ismscopilot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 17:34:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.ismscopilot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.ismscopilot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:43:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ismscopilot.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/ismscopilot-com/security/ismscopilot-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- GRC
- Artificial Intelligence
- Compliance
- ISO 27001
- SOC 2
---
