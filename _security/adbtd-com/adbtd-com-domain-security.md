---
api_specs:
- filename: adbtd-com-account-api-openapi.yml
  format: yaml
  label: adbtd Account API
  slug: adbtd-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-account-api-openapi.yml
- filename: adbtd-com-check-api-openapi.yml
  format: yaml
  label: adbtd Check API
  slug: adbtd-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-check-api-openapi.yml
- filename: adbtd-com-deliverability-api-openapi.yml
  format: yaml
  label: adbtd Deliverability API
  slug: adbtd-com-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-deliverability-api-openapi.yml
- filename: adbtd-com-domains-api-openapi.yml
  format: yaml
  label: adbtd Domains API
  slug: adbtd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-domains-api-openapi.yml
- filename: adbtd-com-ips-api-openapi.yml
  format: yaml
  label: adbtd Ips API
  slug: adbtd-com-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-ips-api-openapi.yml
- filename: adbtd-com-mailboxes-api-openapi.yml
  format: yaml
  label: adbtd Mailboxes API
  slug: adbtd-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-mailboxes-api-openapi.yml
- filename: adbtd-com-me-api-openapi.yml
  format: yaml
  label: adbtd Me API
  slug: adbtd-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-me-api-openapi.yml
- filename: adbtd-com-messages-api-openapi.yml
  format: yaml
  label: adbtd Messages API
  slug: adbtd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-messages-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adbtd.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 14 13:32:28 2027 GMT
  host: adbtd.com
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
name: adbtd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for adbtd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: adbtd
provider_slug: adbtd-com
slug: adbtd-com-domain-security
source_filename: adbtd-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adbtd.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 13:32:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: adbtd.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adbtd-com/security/adbtd-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Infrastructure
- SMTP
- IMAP
- Dedicated IP
- Deliverability
- Webhook
- MCP
---
