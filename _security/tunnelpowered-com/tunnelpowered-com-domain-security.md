---
api_specs:
- filename: tunnelpowered-com-a2a-api-openapi.yml
  format: yaml
  label: Tunnel A2a API
  slug: tunnelpowered-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-a2a-api-openapi.yml
- filename: tunnelpowered-com-ask-api-openapi.yml
  format: yaml
  label: Tunnel Ask API
  slug: tunnelpowered-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-ask-api-openapi.yml
- filename: tunnelpowered-com-discovery-api-openapi.yml
  format: yaml
  label: Tunnel Discovery API
  slug: tunnelpowered-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-discovery-api-openapi.yml
- filename: tunnelpowered-com-identity-api-openapi.yml
  format: yaml
  label: Tunnel Identity API
  slug: tunnelpowered-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-identity-api-openapi.yml
- filename: tunnelpowered-com-knowledge-base-api-openapi.yml
  format: yaml
  label: Tunnel Knowledge Base API
  slug: tunnelpowered-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-knowledge-base-api-openapi.yml
- filename: tunnelpowered-com-landline-api-openapi.yml
  format: yaml
  label: Tunnel Landline API
  slug: tunnelpowered-com-landline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-landline-api-openapi.yml
- filename: tunnelpowered-com-mcp-api-openapi.yml
  format: yaml
  label: Tunnel MCP API
  slug: tunnelpowered-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-mcp-api-openapi.yml
- filename: tunnelpowered-com-trust-api-openapi.yml
  format: yaml
  label: Tunnel Trust API
  slug: tunnelpowered-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tunnelpowered.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 14:59:44 2027 GMT
  host: tunnelpowered.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 14:59:44 2027 GMT
  host: api.tunnelpowered.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tunnel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tunnel, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tunnel
provider_slug: tunnelpowered-com
slug: tunnelpowered-com-domain-security
source_filename: tunnelpowered-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tunnelpowered.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:59:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tunnelpowered.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:59:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tunnelpowered.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tunnelpowered-com/security/tunnelpowered-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Infrastructure
- Security
- Automation
- Company
---
