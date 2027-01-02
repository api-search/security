---
api_specs:
- filename: forter-accounts-api-openapi.yml
  format: yaml
  label: Forter Accounts API
  slug: forter-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forter/openapi/forter-accounts-api-openapi.yml
- filename: forter-data-privacy-api-openapi.yml
  format: yaml
  label: Forter Data Privacy API
  slug: forter-data-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forter/openapi/forter-data-privacy-api-openapi.yml
- filename: forter-disputes-api-openapi.yml
  format: yaml
  label: Forter Disputes API
  slug: forter-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forter/openapi/forter-disputes-api-openapi.yml
- filename: forter-orders-api-openapi.yml
  format: yaml
  label: Forter Orders API
  slug: forter-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forter/openapi/forter-orders-api-openapi.yml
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
  domain: forter.com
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
  - docusign
  - google
  - microsoft
  - miro
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: secure.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 01:44:47 2027 GMT
  host: www.forter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 17:43:44 2027 GMT
  host: docs.forter.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.forter.secure.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Forter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forter, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forter
provider_slug: forter
slug: forter-domain-security
source_filename: forter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:44:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.forter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:43:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.forter.secure.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: forter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: secure.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forter/security/forter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fraud Prevention
- Identity
- Trust
- Payments
- Chargebacks
- Account Protection
- E-Commerce
- Risk Management
- Machine Learning
- A2A
---
