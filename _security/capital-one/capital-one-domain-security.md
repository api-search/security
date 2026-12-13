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
- caa:
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:domainmgr@capitalone.com"
  - 0 issue "entrust.net"
  - 0 issue "digicert.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: capitalone.com
  spf: true
hosts:
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: www.capitalone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: developer.capitalone.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api-sandbox.capitalone.com
  hsts: null
  https: true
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
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.capitalone.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.capitalone.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: null\n- host: api-sandbox.capitalone.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: capitalone.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:domainmgr@capitalone.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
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
