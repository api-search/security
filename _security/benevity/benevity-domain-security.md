---
api_specs:
- filename: benevity-authorization-api-openapi.yml
  format: yaml
  label: Benevity Authorization API
  slug: benevity-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benevity/openapi/benevity-authorization-api-openapi.yml
- filename: benevity-causes-api-openapi.yml
  format: yaml
  label: Benevity Causes API
  slug: benevity-causes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benevity/openapi/benevity-causes-api-openapi.yml
- filename: benevity-giving-api-openapi.yml
  format: yaml
  label: Benevity Giving API
  slug: benevity-giving-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benevity/openapi/benevity-giving-api-openapi.yml
- filename: benevity-receipts-api-openapi.yml
  format: yaml
  label: Benevity Receipts API
  slug: benevity-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benevity/openapi/benevity-receipts-api-openapi.yml
- filename: benevity-spark-api-openapi.yml
  format: yaml
  label: Benevity Spark API
  slug: benevity-spark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/benevity/openapi/benevity-spark-api-openapi.yml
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
  domain: benevity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: benevity.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jul  1 23:59:59 2027 GMT
  host: benevity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: developer.benevity.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: api.benevity.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Benevity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Benevity, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Benevity
provider_slug: benevity
slug: benevity-domain-security
source_filename: benevity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: benevity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.benevity.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.benevity.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: benevity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: benevity.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/benevity/security/benevity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Corporate Social Responsibility
- Workplace Giving
- Donations
- Volunteering
- Non-Profit
- Matching Gifts
- CSR
- ESG
---
