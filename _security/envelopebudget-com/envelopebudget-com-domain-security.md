---
api_specs:
- filename: envelopebudget-com-accounts-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Accounts API
  slug: envelopebudget-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-accounts-api-openapi.yml
- filename: envelopebudget-com-auth-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Auth API
  slug: envelopebudget-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-auth-api-openapi.yml
- filename: envelopebudget-com-envelopes-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Envelopes API
  slug: envelopebudget-com-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-envelopes-api-openapi.yml
- filename: envelopebudget-com-transactions-api-openapi.yml
  format: yaml
  label: EnvelopeBudget Transactions API
  slug: envelopebudget-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envelopebudget-com/openapi/envelopebudget-com-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: envelopebudget.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 15:00:19 2027 GMT
  host: envelopebudget.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 14:55:25 2027 GMT
  host: api.envelopebudget.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: EnvelopeBudget Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EnvelopeBudget, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EnvelopeBudget
provider_slug: envelopebudget-com
slug: envelopebudget-com-domain-security
source_filename: envelopebudget-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: envelopebudget.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:00:19 2027 GMT\n  hsts: false\n- host: api.envelopebudget.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:55:25 2027 GMT\n  hsts: null\ndomains:\n- domain: envelopebudget.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/envelopebudget-com/security/envelopebudget-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Budgeting
- Personal Finance
- Couples
- Families
---
