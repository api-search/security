---
api_specs:
- filename: usestable-com-companies-api-openapi.yml
  format: yaml
  label: Stable Companies API
  slug: usestable-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-companies-api-openapi.yml
- filename: usestable-com-filings-api-openapi.yml
  format: yaml
  label: Stable Filings API
  slug: usestable-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-filings-api-openapi.yml
- filename: usestable-com-locations-api-openapi.yml
  format: yaml
  label: Stable Locations API
  slug: usestable-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-locations-api-openapi.yml
- filename: usestable-com-mail-items-api-openapi.yml
  format: yaml
  label: Stable Mail Items API
  slug: usestable-com-mail-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-mail-items-api-openapi.yml
- filename: usestable-com-shipments-api-openapi.yml
  format: yaml
  label: Stable Shipments API
  slug: usestable-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-shipments-api-openapi.yml
- filename: usestable-com-tags-api-openapi.yml
  format: yaml
  label: Stable Tags API
  slug: usestable-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-tags-api-openapi.yml
- filename: usestable-com-teams-api-openapi.yml
  format: yaml
  label: Stable Teams API
  slug: usestable-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usestable.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 26 11:55:34 2027 GMT
  host: usestable.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stable
provider_slug: usestable-com
slug: usestable-com-domain-security
source_filename: usestable-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usestable.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usestable.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usestable-com/security/usestable-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Virtual Mailbox
- Business Address
- Registered Agent
- Compliance
- Mail Scanning
- Embedded Platforms
---
