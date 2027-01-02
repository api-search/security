---
api_specs:
- filename: skillsdirectory-com-categories-api-openapi.yml
  format: yaml
  label: Skills Directory Categories API
  slug: skillsdirectory-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-categories-api-openapi.yml
- filename: skillsdirectory-com-registry-api-openapi.yml
  format: yaml
  label: Skills Directory Registry API
  slug: skillsdirectory-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-registry-api-openapi.yml
- filename: skillsdirectory-com-scan-api-openapi.yml
  format: yaml
  label: Skills Directory Scan API
  slug: skillsdirectory-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-scan-api-openapi.yml
- filename: skillsdirectory-com-skills-api-openapi.yml
  format: yaml
  label: Skills Directory Skills API
  slug: skillsdirectory-com-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-skills-api-openapi.yml
- filename: skillsdirectory-com-stats-api-openapi.yml
  format: yaml
  label: Skills Directory Stats API
  slug: skillsdirectory-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsdirectory-com/openapi/skillsdirectory-com-stats-api-openapi.yml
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
  domain: skillsdirectory.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 08:43:21 2027 GMT
  host: www.skillsdirectory.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Skills Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skills Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Skills Directory
provider_slug: skillsdirectory-com
slug: skillsdirectory-com-domain-security
source_filename: skillsdirectory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skillsdirectory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:43:21 2027 GMT\n  hsts: false\ndomains:\n- domain: skillsdirectory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skillsdirectory-com/security/skillsdirectory-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agent Skills
- AI Agents
- Claude
- Directory
- Security Scanning
---
