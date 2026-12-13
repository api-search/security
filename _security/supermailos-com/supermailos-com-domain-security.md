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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: supermailos.com
  spf: true
hosts:
- cert_expires: Feb  1 04:49:34 2027 GMT
  host: supermailos.com
  hsts: true
  hsts_max_age: 63072000
  https: true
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
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supermailos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:49:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: supermailos.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supermailos-com/security/supermailos-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Software-as-a-Service
- Business
- Domains
- Productivity
---
