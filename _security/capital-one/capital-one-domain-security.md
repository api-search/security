---
api_specs:
- filename: capital-one-openapi-generated.yml
  format: yaml
  label: Capital One API
  slug: capital-one-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capital-one/openapi/_ae-authored/capital-one-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 iodef "mailto:domainmgr@capitalone.com"
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  - 0 issue "entrust.net"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: capitalone.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: www.capitalone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: developer.capitalone.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api-sandbox.capitalone.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Capital One Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Capital One, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Capital One
provider_slug: capital-one
slug: capital-one-domain-security
source_filename: capital-one-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capitalone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.capitalone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: api-sandbox.capitalone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: capitalone.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:domainmgr@capitalone.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n\
  \  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/capital-one/security/capital-one-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Auto Finance
- Authorization
- Banking
- Credit Cards
- Credit Offers
- Dev Exchange
- Financial Services
- FDX
- Open Banking
- OAuth
- Payments
- Rewards
- United States
- Fortune 500
- Consumer Banking
- Authentication
---
