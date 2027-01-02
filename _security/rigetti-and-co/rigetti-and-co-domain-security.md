---
api_specs:
- filename: rigetti-and-co-account-api-openapi.yml
  format: yaml
  label: Rigetti & Co Account API
  slug: rigetti-and-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-account-api-openapi.yml
- filename: rigetti-and-co-authentication-api-openapi.yml
  format: yaml
  label: Rigetti & Co Authentication API
  slug: rigetti-and-co-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-authentication-api-openapi.yml
- filename: rigetti-and-co-clientapplications-api-openapi.yml
  format: yaml
  label: Rigetti & Co Client Applications API
  slug: rigetti-and-co-clientapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-clientapplications-api-openapi.yml
- filename: rigetti-and-co-endpoints-api-openapi.yml
  format: yaml
  label: Rigetti & Co Endpoints API
  slug: rigetti-and-co-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-endpoints-api-openapi.yml
- filename: rigetti-and-co-engagements-api-openapi.yml
  format: yaml
  label: Rigetti & Co Engagements API
  slug: rigetti-and-co-engagements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-engagements-api-openapi.yml
- filename: rigetti-and-co-quantumprocessors-api-openapi.yml
  format: yaml
  label: Rigetti & Co Quantum Processors API
  slug: rigetti-and-co-quantumprocessors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-quantumprocessors-api-openapi.yml
- filename: rigetti-and-co-reservations-api-openapi.yml
  format: yaml
  label: Rigetti & Co Reservations API
  slug: rigetti-and-co-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-reservations-api-openapi.yml
- filename: rigetti-and-co-rigetti-qcs-api-api-openapi.yml
  format: yaml
  label: Rigetti & Co Rigetti QCS API
  slug: rigetti-and-co-rigetti-qcs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-rigetti-qcs-api-api-openapi.yml
- filename: rigetti-and-co-health-check-api-openapi.yml
  format: yaml
  label: Rigetti & Co Health Check API
  slug: rigetti-and-co-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rigetti-and-co/openapi/rigetti-and-co-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:postmaster@rigetti.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rigetti.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Mar 16 19:40:59 2027 GMT
  host: www.rigetti.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: docs.rigetti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 19 01:16:23 2027 GMT
  host: api.qcs.rigetti.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rigetti & Co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rigetti & Co, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rigetti & Co
provider_slug: rigetti-and-co
slug: rigetti-and-co-domain-security
source_filename: rigetti-and-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 19:40:59 2027 GMT\n  hsts: null\n- host: docs.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.qcs.rigetti.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 01:16:23 2027 GMT\n  hsts: null\ndomains:\n- domain: rigetti.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:postmaster@rigetti.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - cisco\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rigetti-and-co/security/rigetti-and-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Quantum Computing
- Quantum
- Infrastructure
- Developers
- Cloud Computing
- QPU
---
