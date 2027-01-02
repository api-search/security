---
api_specs:
- filename: relativityone-communications-api-openapi.yml
  format: yaml
  label: RelativityOne Communications API
  slug: relativityone-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-communications-api-openapi.yml
- filename: relativityone-custodians-api-openapi.yml
  format: yaml
  label: RelativityOne Custodians API
  slug: relativityone-custodians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-custodians-api-openapi.yml
- filename: relativityone-entities-api-openapi.yml
  format: yaml
  label: RelativityOne Entities API
  slug: relativityone-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-entities-api-openapi.yml
- filename: relativityone-legal-hold-projects-api-openapi.yml
  format: yaml
  label: RelativityOne Legal Hold Projects API
  slug: relativityone-legal-hold-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-legal-hold-projects-api-openapi.yml
- filename: relativityone-preservation-api-openapi.yml
  format: yaml
  label: RelativityOne Preservation API
  slug: relativityone-preservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-preservation-api-openapi.yml
- filename: relativityone-tasks-api-openapi.yml
  format: yaml
  label: RelativityOne Tasks API
  slug: relativityone-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relativityone/openapi/relativityone-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "intermediatecertificate.digitalcertvalidation.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "rapidssl.com"
  - 0 issuewild "stratossl.digitalcertvalidation.com"
  - 0 issuewild "thawte.com"
  - 0 issuewild "volusion.digitalcertvalidation.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: relativity.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: relativity.rest
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: www.relativity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: platform.relativity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: relativity.rest
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RelativityOne Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RelativityOne, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RelativityOne
provider_slug: relativityone
slug: relativityone-domain-security
source_filename: relativityone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.relativity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.relativity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: relativity.rest\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: relativity.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"intermediatecertificate.digitalcertvalidation.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"rapidssl.com\"\n  - 0 issuewild \"stratossl.digitalcertvalidation.com\"\n  - 0 issuewild \"thawte.com\"\n  - 0 issuewild \"volusion.digitalcertvalidation.com\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: relativity.rest\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relativityone/security/relativityone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- eDiscovery
- Legal
- Legal Hold
- Document Management
- Compliance
- Litigation
---
