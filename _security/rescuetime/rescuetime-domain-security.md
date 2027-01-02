---
api_specs:
- filename: rescuetime-resource-openapi-generated.yml
  format: yaml
  label: RescueTime Resource API
  slug: resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-resource-openapi-generated.yml
- filename: rescuetime-analytic-data-openapi-generated.yml
  format: yaml
  label: RescueTime Analytic Data API
  slug: analytic-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rescuetime/openapi/_ae-authored/rescuetime-analytic-data-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 iodef "mailto:operator@rescuetime.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rescuetime.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: May 18 23:59:59 2027 GMT
  host: rescuetime.com
  hsts: true
  hsts_max_age: 631138519
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RescueTime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RescueTime, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RescueTime
provider_slug: rescuetime
slug: rescuetime-domain-security
source_filename: rescuetime-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rescuetime.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 631138519\ndomains:\n- domain: rescuetime.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:operator@rescuetime.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rescuetime/security/rescuetime-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Time Tracking
- Productivity
- Focus
- Timesheets
- MCP
- Analytics
---
