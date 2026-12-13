---
api_specs:
- filename: athennian-openapi-generated.yml
  format: yaml
  label: Athennian Documents API (REST)
  slug: athennian-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athennian/openapi/_ae-authored/athennian-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: athennian.com
  spf: true
hosts:
- cert_expires: Mar  7 06:17:04 2027 GMT
  host: www.athennian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Athennian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Athennian, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Athennian
provider_slug: athennian
slug: athennian-domain-security
source_filename: athennian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.athennian.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:17:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: athennian.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/athennian/security/athennian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Entity Management
- Corporate Governance
- Legal Tech
- GraphQL
- MCP
- SCIM
- Compliance
- Cap Table
---
