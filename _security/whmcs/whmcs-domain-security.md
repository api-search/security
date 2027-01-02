---
api_specs:
- filename: whmcs-authentication-api-openapi.yml
  format: yaml
  label: WHMCS Authentication API
  slug: whmcs-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-authentication-api-openapi.yml
- filename: whmcs-billing-api-openapi.yml
  format: yaml
  label: WHMCS Billing API
  slug: whmcs-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-billing-api-openapi.yml
- filename: whmcs-clients-api-openapi.yml
  format: yaml
  label: WHMCS Clients API
  slug: whmcs-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-clients-api-openapi.yml
- filename: whmcs-domains-api-openapi.yml
  format: yaml
  label: WHMCS Domains API
  slug: whmcs-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-domains-api-openapi.yml
- filename: whmcs-orders-api-openapi.yml
  format: yaml
  label: WHMCS Orders API
  slug: whmcs-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-orders-api-openapi.yml
- filename: whmcs-support-api-openapi.yml
  format: yaml
  label: WHMCS Support API
  slug: whmcs-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-support-api-openapi.yml
- filename: whmcs-system-api-openapi.yml
  format: yaml
  label: WHMCS System API
  slug: whmcs-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whmcs/openapi/whmcs-system-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: whmcs.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - github
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 01:23:23 2027 GMT
  host: www.whmcs.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 17:03:00 2027 GMT
  host: developers.whmcs.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WHMCS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WHMCS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WHMCS
provider_slug: whmcs
slug: whmcs-domain-security
source_filename: whmcs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.whmcs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:23:23 2027 GMT\n  hsts: false\n- host: developers.whmcs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:03:00 2027 GMT\n  hsts: false\ndomains:\n- domain: whmcs.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n\
  \  - facebook\n  - github\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whmcs/security/whmcs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Hosting
- Billing Automation
- Client Management
- Domain Management
- Support Tickets
- Provisioning
---
