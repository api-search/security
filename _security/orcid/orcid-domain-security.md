---
api_specs:
- filename: orcid-address-api-openapi.yml
  format: yaml
  label: ORCID Address API
  slug: orcid-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-address-api-openapi.yml
- filename: orcid-educations-api-openapi.yml
  format: yaml
  label: ORCID Educations API
  slug: orcid-educations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-educations-api-openapi.yml
- filename: orcid-email-api-openapi.yml
  format: yaml
  label: ORCID Email API
  slug: orcid-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-email-api-openapi.yml
- filename: orcid-employments-api-openapi.yml
  format: yaml
  label: ORCID Employments API
  slug: orcid-employments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-employments-api-openapi.yml
- filename: orcid-external-identifiers-api-openapi.yml
  format: yaml
  label: ORCID External Identifiers API
  slug: orcid-external-identifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-external-identifiers-api-openapi.yml
- filename: orcid-fundings-api-openapi.yml
  format: yaml
  label: ORCID Fundings API
  slug: orcid-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-fundings-api-openapi.yml
- filename: orcid-keywords-api-openapi.yml
  format: yaml
  label: ORCID Keywords API
  slug: orcid-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-keywords-api-openapi.yml
- filename: orcid-other-names-api-openapi.yml
  format: yaml
  label: ORCID Other Names API
  slug: orcid-other-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-other-names-api-openapi.yml
- filename: orcid-peer-reviews-api-openapi.yml
  format: yaml
  label: ORCID Peer Reviews API
  slug: orcid-peer-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-peer-reviews-api-openapi.yml
- filename: orcid-person-api-openapi.yml
  format: yaml
  label: ORCID Person API
  slug: orcid-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-person-api-openapi.yml
- filename: orcid-personal-details-api-openapi.yml
  format: yaml
  label: ORCID Personal Details API
  slug: orcid-personal-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-personal-details-api-openapi.yml
- filename: orcid-record-api-openapi.yml
  format: yaml
  label: ORCID Record API
  slug: orcid-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-record-api-openapi.yml
- filename: orcid-researcher-urls-api-openapi.yml
  format: yaml
  label: ORCID Researcher Urls API
  slug: orcid-researcher-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-researcher-urls-api-openapi.yml
- filename: orcid-summary-api-openapi.yml
  format: yaml
  label: ORCID Summary API
  slug: orcid-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-summary-api-openapi.yml
- filename: orcid-works-api-openapi.yml
  format: yaml
  label: ORCID Works API
  slug: orcid-works-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orcid/openapi/orcid-works-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: orcid.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - postman
hosts:
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: orcid.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:44:29 2027 GMT
  host: info.orcid.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 23 23:59:59 2027 GMT
  host: api.orcid.org
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ORCID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ORCID, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ORCID
provider_slug: orcid
slug: orcid-domain-security
source_filename: orcid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orcid.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: false\n- host: info.orcid.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:44:29 2027 GMT\n  hsts: false\n- host: api.orcid.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: orcid.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0\
  \ issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orcid/security/orcid-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Academic
- Identity
- Researchers
- ORCID
- Research Data
---
