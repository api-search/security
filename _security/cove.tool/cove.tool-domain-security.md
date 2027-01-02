---
api_specs:
- filename: cove.tool-authentication-token-api-openapi.yml
  format: yaml
  label: Cove.Tool Authentication Token API
  slug: cove.tool-authentication-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-authentication-token-api-openapi.yml
- filename: cove.tool-daylight-analysis-api-openapi.yml
  format: yaml
  label: Cove.Tool Daylight Analysis API
  slug: cove.tool-daylight-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-daylight-analysis-api-openapi.yml
- filename: cove.tool-energy-codes-api-openapi.yml
  format: yaml
  label: Cove.Tool Energy Codes API
  slug: cove.tool-energy-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-energy-codes-api-openapi.yml
- filename: cove.tool-profiles-api-openapi.yml
  format: yaml
  label: Cove.Tool Profiles API
  slug: cove.tool-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-profiles-api-openapi.yml
- filename: cove.tool-project-geometry-api-openapi.yml
  format: yaml
  label: Cove.Tool Project Geometry API
  slug: cove.tool-project-geometry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-project-geometry-api-openapi.yml
- filename: cove.tool-projects-api-openapi.yml
  format: yaml
  label: Cove.Tool Projects API
  slug: cove.tool-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-projects-api-openapi.yml
- filename: cove.tool-user-api-openapi.yml
  format: yaml
  label: Cove.Tool User API
  slug: cove.tool-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cove.tool/openapi/cove.tool-user-api-openapi.yml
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
  domain: cove.inc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: covetool.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar  6 21:11:41 2027 GMT
  host: cove.inc
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 15:38:56 2027 GMT
  host: developers.covetool.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.2
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: app.covetool.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cove.Tool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cove.Tool, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cove.Tool
provider_slug: cove.tool
slug: cove.tool-domain-security
source_filename: cove.tool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cove.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:11:41 2027 GMT\n  hsts: false\n- host: developers.covetool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 19 15:38:56 2027 GMT\n  hsts: false\n- host: app.covetool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cove.inc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: covetool.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cove.tool/security/cove.tool-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Building Performance
- Energy Modeling
- Daylight Analysis
- Sustainability
- Architecture
- AEC
- Simulation
- Embodied Carbon
- Building Design
---
