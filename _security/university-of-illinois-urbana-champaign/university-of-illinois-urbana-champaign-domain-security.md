---
api_specs:
- filename: university-of-illinois-urbana-champaign-services-api-openapi.yml
  format: yaml
  label: Rokwire Core Building Block API
  slug: rokwire-core-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-client-api-openapi.yml
  format: yaml
  label: Rokwire Gateway Building Block API
  slug: rokwire-gateway-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign App Configuration API
  slug: university-of-illinois-urbana-champaign-app-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Capabilities API
  slug: university-of-illinois-urbana-champaign-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-catalog-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Catalog API
  slug: university-of-illinois-urbana-champaign-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-catalog-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-contributions-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Contributions API
  slug: university-of-illinois-urbana-champaign-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-contributions-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-schedule-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Schedule API
  slug: university-of-illinois-urbana-champaign-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-schedule-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-talents-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Talents API
  slug: university-of-illinois-urbana-champaign-talents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-talents-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-admin-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Admin API
  slug: university-of-illinois-urbana-champaign-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-bbs-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign BBs API
  slug: university-of-illinois-urbana-champaign-bbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-system-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign System API
  slug: university-of-illinois-urbana-champaign-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml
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
  domain: illinois.edu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- host: illinois.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
- cert_expires: Jun 26 00:50:22 2027 GMT
  host: api.rokwire.illinois.edu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: courses.illinois.edu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Illinois Urbana-Champaign Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Illinois Urbana-Champaign, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: University of Illinois Urbana-Champaign
provider_slug: university-of-illinois-urbana-champaign
slug: university-of-illinois-urbana-champaign-domain-security
source_filename: university-of-illinois-urbana-champaign-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: illinois.edu\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\n- host: api.rokwire.illinois.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 00:50:22 2027 GMT\n  hsts: null\n- host: courses.illinois.edu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: illinois.edu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/security/university-of-illinois-urbana-champaign-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Illinois
- Big Ten
- Land-Grant University
- Course Catalog
- Research Data
- Research Repository
- Open Data
- Identity Federation
- OAI-PMH
- Library
- Research Computing
- Open Source
---
