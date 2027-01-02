---
api_specs:
- filename: pingone-platform-api
  format: yaml
  label: PingOne Platform API
  slug: platform-api
  spec_type: Postman
  url: https://www.postman.com/ping-identity/pingone/collection/xu0baxr/pingone-platform-api
- filename: pingone-applications-api-openapi.yml
  format: yaml
  label: PingOne Applications API
  slug: pingone-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingone/openapi/pingone-applications-api-openapi.yml
- filename: pingone-authentication-api-openapi.yml
  format: yaml
  label: PingOne Authentication API
  slug: pingone-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingone/openapi/pingone-authentication-api-openapi.yml
- filename: pingone-environments-api-openapi.yml
  format: yaml
  label: PingOne Environments API
  slug: pingone-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingone/openapi/pingone-environments-api-openapi.yml
- filename: pingone-populations-api-openapi.yml
  format: yaml
  label: PingOne Populations API
  slug: pingone-populations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingone/openapi/pingone-populations-api-openapi.yml
- filename: pingone-users-api-openapi.yml
  format: yaml
  label: PingOne Users API
  slug: pingone-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingone/openapi/pingone-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pingidentity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
  - twilio
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:sitereliability@pingidentity.com"
  - 0 issue "pki.goog"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pingone.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 14 16:36:32 2027 GMT
  host: www.pingidentity.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: apidocs.pingidentity.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 13:07:35 2027 GMT
  host: api.pingone.com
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
name: PingOne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PingOne, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PingOne
provider_slug: pingone
slug: pingone-domain-security
source_filename: pingone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pingidentity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 16:36:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: apidocs.pingidentity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: api.pingone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 13:07:35 2027 GMT\n  hsts: null\ndomains:\n- domain: pingidentity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pingone.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:sitereliability@pingidentity.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pingone/security/pingone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Authentication
- Authorization
- SSO
- Multi-Factor Authentication
- Identity and Access Management
- CIAM
- Identity Federation
---
