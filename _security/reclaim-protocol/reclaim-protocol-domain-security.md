---
api_specs:
- filename: reclaim-protocol-agents-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Agents API
  slug: reclaim-protocol-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-agents-api-openapi.yml
- filename: reclaim-protocol-billing-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Billing API
  slug: reclaim-protocol-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-billing-api-openapi.yml
- filename: reclaim-protocol-callbacks-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Callbacks API
  slug: reclaim-protocol-callbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-callbacks-api-openapi.yml
- filename: reclaim-protocol-contributions-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Contributions API
  slug: reclaim-protocol-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-contributions-api-openapi.yml
- filename: reclaim-protocol-discovery-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Discovery API
  slug: reclaim-protocol-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-discovery-api-openapi.yml
- filename: reclaim-protocol-mcp-api-openapi.yml
  format: yaml
  label: Reclaim Protocol MCP API
  slug: reclaim-protocol-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-mcp-api-openapi.yml
- filename: reclaim-protocol-meta-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Meta API
  slug: reclaim-protocol-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-meta-api-openapi.yml
- filename: reclaim-protocol-organizations-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Organizations API
  slug: reclaim-protocol-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-organizations-api-openapi.yml
- filename: reclaim-protocol-providers-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Providers API
  slug: reclaim-protocol-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-providers-api-openapi.yml
- filename: reclaim-protocol-verification-clients-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Verification Clients API
  slug: reclaim-protocol-verification-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-verification-clients-api-openapi.yml
- filename: reclaim-protocol-zkfetch-api-openapi.yml
  format: yaml
  label: Reclaim Protocol Zk Fetch API
  slug: reclaim-protocol-zkfetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reclaim-protocol/openapi/reclaim-protocol-zkfetch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reclaimprotocol.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Jul  4 10:05:25 2027 GMT
  host: reclaimprotocol.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reclaim Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reclaim Protocol, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reclaim Protocol
provider_slug: reclaim-protocol
slug: reclaim-protocol-domain-security
source_filename: reclaim-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reclaimprotocol.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  4 10:05:25 2027 GMT\n  hsts: false\ndomains:\n- domain: reclaimprotocol.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reclaim-protocol/security/reclaim-protocol-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Identity Verification
- Zero-Knowledge Proofs
- zkTLS
- Data Verification
- Privacy
- Web3
- Attestation
---
