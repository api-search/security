---
api_specs:
- filename: digital-realty-auth-api-openapi.yml
  format: yaml
  label: Digital Realty Auth API
  slug: digital-realty-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-realty/openapi/digital-realty-auth-api-openapi.yml
- filename: digital-realty-facility-access-api-openapi.yml
  format: yaml
  label: Digital Realty Facility Access API
  slug: digital-realty-facility-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-realty/openapi/digital-realty-facility-access-api-openapi.yml
- filename: digital-realty-remotehands-tickets-api-openapi.yml
  format: yaml
  label: Digital Realty Remotehands Tickets API
  slug: digital-realty-remotehands-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digital-realty/openapi/digital-realty-remotehands-tickets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: digitalrealty.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Jan 21 00:36:09 2027 GMT
  host: www.digitalrealty.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: developer.digitalrealty.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: api.digitalrealty.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Digital Realty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digital Realty, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Digital Realty
provider_slug: digital-realty
slug: digital-realty-domain-security
source_filename: digital-realty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.digitalrealty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 00:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.digitalrealty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.digitalrealty.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: digitalrealty.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n\
  \  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digital-realty/security/digital-realty-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Center
- Colocation
- Cloud
- Infrastructure
- Sustainability
---
