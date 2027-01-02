---
api_specs:
- filename: upguard-breaches-api-openapi.yml
  format: yaml
  label: UpGuard Breaches API
  slug: upguard-breaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-breaches-api-openapi.yml
- filename: upguard-bulk-api-openapi.yml
  format: yaml
  label: UpGuard Bulk API
  slug: upguard-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-bulk-api-openapi.yml
- filename: upguard-dataleaks-api-openapi.yml
  format: yaml
  label: UpGuard Dataleaks API
  slug: upguard-dataleaks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-dataleaks-api-openapi.yml
- filename: upguard-domains-api-openapi.yml
  format: yaml
  label: UpGuard Domains API
  slug: upguard-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-domains-api-openapi.yml
- filename: upguard-labels-api-openapi.yml
  format: yaml
  label: UpGuard Labels API
  slug: upguard-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-labels-api-openapi.yml
- filename: upguard-notifications-api-openapi.yml
  format: yaml
  label: UpGuard Notifications API
  slug: upguard-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-notifications-api-openapi.yml
- filename: upguard-organisation-api-openapi.yml
  format: yaml
  label: UpGuard Organisation API
  slug: upguard-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-organisation-api-openapi.yml
- filename: upguard-reports-api-openapi.yml
  format: yaml
  label: UpGuard Reports API
  slug: upguard-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-reports-api-openapi.yml
- filename: upguard-risks-api-openapi.yml
  format: yaml
  label: UpGuard Risks API
  slug: upguard-risks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-risks-api-openapi.yml
- filename: upguard-subsidiaries-api-openapi.yml
  format: yaml
  label: UpGuard Subsidiaries API
  slug: upguard-subsidiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-subsidiaries-api-openapi.yml
- filename: upguard-threatmonitoring-api-openapi.yml
  format: yaml
  label: UpGuard Threatmonitoring API
  slug: upguard-threatmonitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-threatmonitoring-api-openapi.yml
- filename: upguard-trust-exchange-api-openapi.yml
  format: yaml
  label: UpGuard Trust Exchange API
  slug: upguard-trust-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-trust-exchange-api-openapi.yml
- filename: upguard-typosquat-api-openapi.yml
  format: yaml
  label: UpGuard Typosquat API
  slug: upguard-typosquat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-typosquat-api-openapi.yml
- filename: upguard-userrisk-api-openapi.yml
  format: yaml
  label: UpGuard Userrisk API
  slug: upguard-userrisk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-userrisk-api-openapi.yml
- filename: upguard-vendors-api-openapi.yml
  format: yaml
  label: UpGuard Vendors API
  slug: upguard-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-vendors-api-openapi.yml
- filename: upguard-vulnerabilities-api-openapi.yml
  format: yaml
  label: UpGuard Vulnerabilities API
  slug: upguard-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-vulnerabilities-api-openapi.yml
- filename: upguard-webhooks-api-openapi.yml
  format: yaml
  label: UpGuard Webhooks API
  slug: upguard-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-webhooks-api-openapi.yml
- filename: upguard-ips-api-openapi.yml
  format: yaml
  label: UpGuard Ips API
  slug: upguard-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upguard/openapi/upguard-ips-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: upguard.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - slack
hosts:
- cert_expires: Feb 25 21:03:45 2027 GMT
  host: www.upguard.com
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
- cert_expires: Mar 14 03:59:43 2027 GMT
  host: cyber-risk.upguard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UpGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpGuard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: UpGuard
provider_slug: upguard
slug: upguard-domain-security
source_filename: upguard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.upguard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cyber-risk.upguard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 03:59:43 2027 GMT\n  hsts: null\ndomains:\n- domain: upguard.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n\
  \  - miro\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upguard/security/upguard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Third-Party Risk Management
- Attack Surface Management
- Vendor Risk
- Security Ratings
- Data Leaks
- Threat Intelligence
- Risk Management
---
