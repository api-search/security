---
api_specs:
- filename: connexis-cash-accounts-api-openapi.yml
  format: yaml
  label: Connexis Cash Accounts API
  slug: connexis-cash-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-accounts-api-openapi.yml
- filename: connexis-cash-balances-api-openapi.yml
  format: yaml
  label: Connexis Cash Balances API
  slug: connexis-cash-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-balances-api-openapi.yml
- filename: connexis-cash-beneficiaries-api-openapi.yml
  format: yaml
  label: Connexis Cash Beneficiaries API
  slug: connexis-cash-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-beneficiaries-api-openapi.yml
- filename: connexis-cash-consents-api-openapi.yml
  format: yaml
  label: Connexis Cash Consents API
  slug: connexis-cash-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-consents-api-openapi.yml
- filename: connexis-cash-transactions-api-openapi.yml
  format: yaml
  label: Connexis Cash Transactions API
  slug: connexis-cash-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-transactions-api-openapi.yml
- filename: connexis-cash-aisp-api-openapi.yml
  format: yaml
  label: Connexis Cash AISP API
  slug: connexis-cash-aisp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connexis-cash/openapi/connexis-cash-aisp-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "entrust.net"
  - 0 issuewild ";"
  - 0 issue "globalsign.com"
  - 0 issue "d-trust.net"
  - 0 issue "digicert.com"
  - 0 iodef "mailto:report-abuse@globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bnpparibas.com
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
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: cashmanagement.bnpparibas.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: developers.cib.bnpparibas.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: psd2.api.cib.bnpparibas.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Connexis Cash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Connexis Cash, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Connexis Cash
provider_slug: connexis-cash
slug: connexis-cash-domain-security
source_filename: connexis-cash-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cashmanagement.bnpparibas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cib.bnpparibas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: false\n- host: psd2.api.cib.bnpparibas.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bnpparibas.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \";\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"d-trust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:report-abuse@globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n\
  \  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connexis-cash/security/connexis-cash-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Account Information
- BNP Paribas
- Cash Management
- Corporate Banking
- Digital Banking
- Liquidity Management
- Open Banking
- Payments
- PSD2
- STET
- Strong Customer Authentication
---
