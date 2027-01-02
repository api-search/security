---
api_specs:
- filename: qatar-client-registration-api-openapi.yml
  format: yaml
  label: Qatar University Client Registration API
  slug: qatar-client-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qatar/openapi/qatar-client-registration-api-openapi.yml
- filename: qatar-discovery-api-openapi.yml
  format: yaml
  label: Qatar University Discovery API
  slug: qatar-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qatar/openapi/qatar-discovery-api-openapi.yml
- filename: qatar-oai-pmh-api-openapi.yml
  format: yaml
  label: Qatar University OAI PMH API
  slug: qatar-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qatar/openapi/qatar-oai-pmh-api-openapi.yml
- filename: qatar-openid-connect-api-openapi.yml
  format: yaml
  label: Qatar University OpenID Connect API
  slug: qatar-openid-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qatar/openapi/qatar-openid-connect-api-openapi.yml
- filename: qatar-oauth-api-openapi.yml
  format: yaml
  label: Qatar University O Auth API
  slug: qatar-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qatar/openapi/qatar-oauth-api-openapi.yml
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
  domain: qu.edu.qa
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
hosts:
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: www.qu.edu.qa
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 17 23:59:59 2027 GMT
  host: sso.qu.edu.qa
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb  5 23:07:49 2027 GMT
  host: qspace.qu.edu.qa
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
name: Qatar University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qatar University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qatar University
provider_slug: qatar
slug: qatar-domain-security
source_filename: qatar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qu.edu.qa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sso.qu.edu.qa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 17 23:59:59 2027 GMT\n  hsts: null\n- host: qspace.qu.edu.qa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qu.edu.qa\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qatar/security/qatar-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Education
- Higher Education
- University
- Qatar
- Middle East
- Research
- Identity Federation
- Scholarly Publishing
- Research Repository
- Open Access
- OAI-PMH
- SAML
---
