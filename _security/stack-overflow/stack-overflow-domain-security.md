---
api_specs:
- filename: stack-overflow-answers-api-openapi.yml
  format: yaml
  label: Stack Overflow Answers API
  slug: stack-overflow-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-answers-api-openapi.yml
- filename: stack-overflow-articles-api-openapi.yml
  format: yaml
  label: Stack Overflow Articles API
  slug: stack-overflow-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-articles-api-openapi.yml
- filename: stack-overflow-badges-api-openapi.yml
  format: yaml
  label: Stack Overflow Badges API
  slug: stack-overflow-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-badges-api-openapi.yml
- filename: stack-overflow-comments-api-openapi.yml
  format: yaml
  label: Stack Overflow Comments API
  slug: stack-overflow-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-comments-api-openapi.yml
- filename: stack-overflow-questions-api-openapi.yml
  format: yaml
  label: Stack Overflow Questions API
  slug: stack-overflow-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-questions-api-openapi.yml
- filename: stack-overflow-search-api-openapi.yml
  format: yaml
  label: Stack Overflow Search API
  slug: stack-overflow-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-search-api-openapi.yml
- filename: stack-overflow-smes-api-openapi.yml
  format: yaml
  label: Stack Overflow SMEs API
  slug: stack-overflow-smes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-smes-api-openapi.yml
- filename: stack-overflow-tags-api-openapi.yml
  format: yaml
  label: Stack Overflow Tags API
  slug: stack-overflow-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-tags-api-openapi.yml
- filename: stack-overflow-user-groups-api-openapi.yml
  format: yaml
  label: Stack Overflow User Groups API
  slug: stack-overflow-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-user-groups-api-openapi.yml
- filename: stack-overflow-users-api-openapi.yml
  format: yaml
  label: Stack Overflow Users API
  slug: stack-overflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stack-overflow/openapi/stack-overflow-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 128 iodef "mailto:sysadmin-team@stackoverflow.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stackoverflow.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 128 iodef "mailto:sysadmin-team@stackoverflow.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stackexchange.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 12:03:38 2027 GMT
  host: stackoverflow.com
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
- cert_expires: Mar  1 02:51:27 2027 GMT
  host: api.stackexchange.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 08:36:56 2027 GMT
  host: api.stackoverflowteams.com
  hsts: true
  hsts_max_age: 10368000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stack Overflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stack Overflow, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stack Overflow
provider_slug: stack-overflow
slug: stack-overflow-domain-security
source_filename: stack-overflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackoverflow.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 12:03:38 2027 GMT\n  hsts: null\n- host: api.stackexchange.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 02:51:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stackoverflowteams.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 08:36:56 2027 GMT\n  hsts: true\n  hsts_max_age: 10368000\ndomains:\n- domain: stackoverflow.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 128 iodef \"mailto:sysadmin-team@stackoverflow.com\"\n  - 0 issue \"comodoca.com\"\
  \n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stackexchange.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 128 iodef \"mailto:sysadmin-team@stackoverflow.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stack-overflow/security/stack-overflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Answers
- Code
- Developer Community
- Developer Tools
- Knowledge Base
- Programming
- Q&A
- Questions
- Stack Overflow
---
