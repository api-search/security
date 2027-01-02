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
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sigelo.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 11:50:30 2027 GMT
  host: sigelo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: sigelo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sigelo, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: sigelo
provider_slug: sigelo-io
slug: sigelo-io-domain-security
source_filename: sigelo-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigelo.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:50:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sigelo.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigelo-io/security/sigelo-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Identity
- Open Source
- Decentralized
- Agents
---
