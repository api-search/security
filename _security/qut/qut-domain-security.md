---
api_specs:
- filename: qut-authorization-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Authorization API
  slug: qut-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-authorization-api-openapi.yml
- filename: qut-client-registration-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Client Registration API
  slug: qut-client-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-client-registration-api-openapi.yml
- filename: qut-datasets-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Datasets API
  slug: qut-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-datasets-api-openapi.yml
- filename: qut-discovery-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Discovery API
  slug: qut-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-discovery-api-openapi.yml
- filename: qut-identity-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Identity API
  slug: qut-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-identity-api-openapi.yml
- filename: qut-oai-pmh-api-openapi.yml
  format: yaml
  label: Queensland University of Technology OAI PMH API
  slug: qut-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-oai-pmh-api-openapi.yml
- filename: qut-token-api-openapi.yml
  format: yaml
  label: Queensland University of Technology Token API
  slug: qut-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qut/openapi/qut-token-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issue "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qut.edu.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aaf.edu.au
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 06:20:10 2027 GMT
  host: www.qut.edu.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:36:07 2027 GMT
  host: aaf.edu.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  9 23:59:59 2027 GMT
  host: idp.qut.edu.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Queensland University of Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Queensland University of Technology, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Queensland University of Technology
provider_slug: qut
slug: qut-domain-security
source_filename: qut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.qut.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:20:10 2027 GMT\n  hsts: null\n- host: aaf.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:36:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: idp.qut.edu.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: qut.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n\
  \  - dropbox\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aaf.edu.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qut/security/qut-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Australia
- Research
- Research Repository
- Identity Federation
- OAI-PMH
- SAML
- Institutional Repository
- Open Access
---
