---
api_specs:
- filename: gadjah-mada-university-discovery-api-openapi.yml
  format: yaml
  label: Gadjah Mada University Discovery API
  slug: gadjah-mada-university-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-discovery-api-openapi.yml
- filename: gadjah-mada-university-infra-api-openapi.yml
  format: yaml
  label: Gadjah Mada University Infra API
  slug: gadjah-mada-university-infra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-infra-api-openapi.yml
- filename: gadjah-mada-university-oai-pmh-api-openapi.yml
  format: yaml
  label: Gadjah Mada University OAI PMH API
  slug: gadjah-mada-university-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-oai-pmh-api-openapi.yml
- filename: gadjah-mada-university-social-login-api-openapi.yml
  format: yaml
  label: Gadjah Mada University Social Login API
  slug: gadjah-mada-university-social-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-social-login-api-openapi.yml
- filename: gadjah-mada-university-oauth2-api-openapi.yml
  format: yaml
  label: Gadjah Mada University O Auth2 API
  slug: gadjah-mada-university-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-oauth2-api-openapi.yml
- filename: gadjah-mada-university-me-api-openapi.yml
  format: yaml
  label: Gadjah Mada University Me API
  slug: gadjah-mada-university-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-me-api-openapi.yml
- filename: gadjah-mada-university-user-api-openapi.yml
  format: yaml
  label: Gadjah Mada University User API
  slug: gadjah-mada-university-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gadjah-mada-university/openapi/gadjah-mada-university-user-api-openapi.yml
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
  domain: ugm.ac.id
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: ugm.ac.id
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: sso.ugm.ac.id
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 10 19:06:27 2027 GMT
  host: dti.ugm.ac.id
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gadjah Mada University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gadjah Mada University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gadjah Mada University
provider_slug: gadjah-mada-university
slug: gadjah-mada-university-domain-security
source_filename: gadjah-mada-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ugm.ac.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sso.ugm.ac.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: false\n- host: dti.ugm.ac.id\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 19:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: ugm.ac.id\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - cisco\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gadjah-mada-university/security/gadjah-mada-university-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Indonesia
- Research
- Identity Federation
- Authentication
- OAuth
- Research Repository
- Scholarly Publishing
- OAI-PMH
- Library
---
