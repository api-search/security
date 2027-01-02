---
api_specs:
- filename: supermailos-com-agent-inboxes-api-openapi.yml
  format: yaml
  label: SuperMailOS Agent inboxes API
  slug: supermailos-com-agent-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-agent-inboxes-api-openapi.yml
- filename: supermailos-com-approvals-api-openapi.yml
  format: yaml
  label: SuperMailOS Approvals API
  slug: supermailos-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-approvals-api-openapi.yml
- filename: supermailos-com-attachments-api-openapi.yml
  format: yaml
  label: SuperMailOS Attachments API
  slug: supermailos-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-attachments-api-openapi.yml
- filename: supermailos-com-domains-api-openapi.yml
  format: yaml
  label: SuperMailOS Domains API
  slug: supermailos-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-domains-api-openapi.yml
- filename: supermailos-com-mailboxes-api-openapi.yml
  format: yaml
  label: SuperMailOS Mailboxes API
  slug: supermailos-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-mailboxes-api-openapi.yml
- filename: supermailos-com-messages-api-openapi.yml
  format: yaml
  label: SuperMailOS Messages API
  slug: supermailos-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-messages-api-openapi.yml
- filename: supermailos-com-sending-api-openapi.yml
  format: yaml
  label: SuperMailOS Sending API
  slug: supermailos-com-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-sending-api-openapi.yml
- filename: supermailos-com-threads-api-openapi.yml
  format: yaml
  label: SuperMailOS Threads API
  slug: supermailos-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-threads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: supermailos.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  9 20:53:17 2027 GMT
  host: supermailos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperMailOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperMailOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SuperMailOS
provider_slug: supermailos-com
slug: supermailos-com-domain-security
source_filename: supermailos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supermailos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 20:53:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: supermailos.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supermailos-com/security/supermailos-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Software-as-a-Service
- Business
- Domains
- Productivity
---
