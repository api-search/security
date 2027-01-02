---
api_specs:
- filename: rippit-com-bulk-api-openapi.yml
  format: yaml
  label: Rippit Bulk API
  slug: rippit-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-api-openapi.yml
- filename: rippit-com-bulk-export-api-openapi.yml
  format: yaml
  label: Rippit Bulk Export API
  slug: rippit-com-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-export-api-openapi.yml
- filename: rippit-com-bulk-ingest-api-openapi.yml
  format: yaml
  label: Rippit Bulk Ingest API
  slug: rippit-com-bulk-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rippit-com/openapi/rippit-com-bulk-ingest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 iodef "mailto:info.dmarc@rippit.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rippit.com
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
hosts:
- cert_expires: Feb 12 03:57:46 2027 GMT
  host: rippit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 02:27:49 2027 GMT
  host: docs.rippit.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: integrations.rippit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rippit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rippit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rippit
provider_slug: rippit-com
slug: rippit-com-domain-security
source_filename: rippit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rippit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 03:57:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.rippit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 02:27:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: integrations.rippit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: rippit.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 iodef \"mailto:info.dmarc@rippit.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rippit-com/security/rippit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Platform
- Artificial Intelligence
- Growth Data
- Integration
- Analytics
---
