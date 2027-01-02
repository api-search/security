---
api_specs:
- filename: skillsail-com-health-api-openapi.yml
  format: yaml
  label: Skillsail Health API
  slug: skillsail-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-health-api-openapi.yml
- filename: skillsail-com-mcp-api-openapi.yml
  format: yaml
  label: Skillsail MCP API
  slug: skillsail-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-mcp-api-openapi.yml
- filename: skillsail-com-openapi-json-api-openapi.yml
  format: yaml
  label: Skillsail Openapi.json API
  slug: skillsail-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-openapi-json-api-openapi.yml
- filename: skillsail-com-well-known-api-openapi.yml
  format: yaml
  label: Skillsail .well Known API
  slug: skillsail-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skillsail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 11:06:20 2027 GMT
  host: skillsail.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Skillsail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skillsail, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skillsail
provider_slug: skillsail-com
slug: skillsail-com-domain-security
source_filename: skillsail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skillsail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:06:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skillsail.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillsail-com/security/skillsail-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- E-Learning
- Artificial Intelligence
- Course Authoring
- SCORM
- Localization
- Translation
- MCP
---
