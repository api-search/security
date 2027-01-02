---
api_specs:
- filename: ather-quantum-com-adoption-api-openapi.yml
  format: yaml
  label: Quantum Aether Adoption API
  slug: ather-quantum-com-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-adoption-api-openapi.yml
- filename: ather-quantum-com-agent-api-openapi.yml
  format: yaml
  label: Quantum Aether Agent API
  slug: ather-quantum-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-agent-api-openapi.yml
- filename: ather-quantum-com-attestation-api-openapi.yml
  format: yaml
  label: Quantum Aether Attestation API
  slug: ather-quantum-com-attestation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-attestation-api-openapi.yml
- filename: ather-quantum-com-badge-api-openapi.yml
  format: yaml
  label: Quantum Aether Badge API
  slug: ather-quantum-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-badge-api-openapi.yml
- filename: ather-quantum-com-crypto-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto API
  slug: ather-quantum-com-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-api-openapi.yml
- filename: ather-quantum-com-crypto-check-api-openapi.yml
  format: yaml
  label: Quantum Aether Crypto Check API
  slug: ather-quantum-com-crypto-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-crypto-check-api-openapi.yml
- filename: ather-quantum-com-mcp-api-openapi.yml
  format: yaml
  label: Quantum Aether MCP API
  slug: ather-quantum-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-api-openapi.yml
- filename: ather-quantum-com-mcp-index-api-openapi.yml
  format: yaml
  label: Quantum Aether Mcp Index API
  slug: ather-quantum-com-mcp-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-mcp-index-api-openapi.yml
- filename: ather-quantum-com-orders-api-openapi.yml
  format: yaml
  label: Quantum Aether Orders API
  slug: ather-quantum-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-orders-api-openapi.yml
- filename: ather-quantum-com-quantum-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Quantum Scan API
  slug: ather-quantum-com-quantum-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-quantum-scan-api-openapi.yml
- filename: ather-quantum-com-receipts-api-openapi.yml
  format: yaml
  label: Quantum Aether Receipts API
  slug: ather-quantum-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-receipts-api-openapi.yml
- filename: ather-quantum-com-scan-api-openapi.yml
  format: yaml
  label: Quantum Aether Scan API
  slug: ather-quantum-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-scan-api-openapi.yml
- filename: ather-quantum-com-well-known-api-openapi.yml
  format: yaml
  label: Quantum Aether .well Known API
  slug: ather-quantum-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-well-known-api-openapi.yml
- filename: ather-quantum-com-x402-api-openapi.yml
  format: yaml
  label: Quantum Aether X402 API
  slug: ather-quantum-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ather-quantum-com/openapi/ather-quantum-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ather-quantum.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 15:33:49 2027 GMT
  host: ather-quantum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantum Aether Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantum Aether, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Quantum Aether
provider_slug: ather-quantum-com
slug: ather-quantum-com-domain-security
source_filename: ather-quantum-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ather-quantum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ather-quantum.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ather-quantum-com/security/ather-quantum-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Post-Quantum Cryptography
- TLS
- Security
- Scanning
- MCP
- x402
- A2A
- Compliance
---
