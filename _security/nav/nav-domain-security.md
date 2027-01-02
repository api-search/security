---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:eng-serv@nav.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nav.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jul  1 19:39:56 2027 GMT
  host: www.nav.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jul  1 19:39:56 2027 GMT
  host: api-docs.nav.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jul  1 19:39:56 2027 GMT
  host: api.nav.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nav Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nav, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nav
provider_slug: nav
slug: nav-domain-security
source_filename: nav-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nav.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 19:39:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api-docs.nav.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 19:39:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.nav.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jul  1 19:39:56 2027 GMT\n  hsts: null\ndomains:\n- domain: nav.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:eng-serv@nav.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - docusign\n  - facebook\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nav/security/nav-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Business Credit
- Small Business
- Financial Services
- Embedded Finance
- Lending
- Credit Score
- Credit Reporting
- Financing Marketplace
- Fintech
- Partner API
---
