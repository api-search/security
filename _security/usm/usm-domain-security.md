---
api_specs:
- filename: usm-export-api-openapi.yml
  format: yaml
  label: Universiti Sains Malaysia Export API
  slug: usm-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usm/openapi/usm-export-api-openapi.yml
- filename: usm-oai-pmh-api-openapi.yml
  format: yaml
  label: Universiti Sains Malaysia OAI PMH API
  slug: usm-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usm/openapi/usm-oai-pmh-api-openapi.yml
- filename: usm-repository-api-openapi.yml
  format: yaml
  label: Universiti Sains Malaysia Repository API
  slug: usm-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usm/openapi/usm-repository-api-openapi.yml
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
  domain: usm.my
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 01:56:24 2027 GMT
  host: www.usm.my
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 12:42:59 2027 GMT
  host: shibsso.usm.my
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 01:56:24 2027 GMT
  host: elearning.usm.my
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universiti Sains Malaysia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universiti Sains Malaysia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Universiti Sains Malaysia
provider_slug: usm
slug: usm-domain-security
source_filename: usm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.usm.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:56:24 2027 GMT\n  hsts: false\n- host: shibsso.usm.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:42:59 2027 GMT\n  hsts: null\n- host: elearning.usm.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:56:24 2027 GMT\n  hsts: false\ndomains:\n- domain: usm.my\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usm/security/usm-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- University
- Higher Education
- Education
- Public Research University
- Malaysia
- Southeast Asia
- Research
- Open Access
- Institutional Repository
- OAI-PMH
- EPrints
- Identity Federation
- Shibboleth
- SAML
- Crossref
---
