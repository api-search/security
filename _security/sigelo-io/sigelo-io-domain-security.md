---
api_specs:
- filename: sigelo-io-agent-api-openapi.yml
  format: yaml
  label: sigelo Agent API
  slug: sigelo-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-agent-api-openapi.yml
- filename: sigelo-io-approval-api-openapi.yml
  format: yaml
  label: sigelo Approval API
  slug: sigelo-io-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-approval-api-openapi.yml
- filename: sigelo-io-delegation-api-openapi.yml
  format: yaml
  label: sigelo Delegation API
  slug: sigelo-io-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-delegation-api-openapi.yml
- filename: sigelo-io-owner-api-openapi.yml
  format: yaml
  label: sigelo Owner API
  slug: sigelo-io-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-owner-api-openapi.yml
- filename: sigelo-io-read-api-openapi.yml
  format: yaml
  label: sigelo Read API
  slug: sigelo-io-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigelo-io/openapi/sigelo-io-read-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: sigelo.io
  spf: true
hosts:
- cert_expires: Jan 22 11:50:30 2027 GMT
  host: sigelo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sigelo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sigelo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: sigelo
provider_slug: sigelo-io
slug: sigelo-io-domain-security
source_filename: sigelo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigelo.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:50:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sigelo.io\n  dnssec: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigelo-io/security/sigelo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Identity
- Open Source
- Decentralized
- Agents
---
