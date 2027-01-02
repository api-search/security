---
api_specs:
- filename: freestyle-sh-auth-api-openapi.yml
  format: yaml
  label: Freestyle Auth API
  slug: freestyle-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-auth-api-openapi.yml
- filename: freestyle-sh-certs-api-openapi.yml
  format: yaml
  label: Freestyle Certs API
  slug: freestyle-sh-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-certs-api-openapi.yml
- filename: freestyle-sh-cron-api-openapi.yml
  format: yaml
  label: Freestyle Cron API
  slug: freestyle-sh-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-cron-api-openapi.yml
- filename: freestyle-sh-dns-api-openapi.yml
  format: yaml
  label: Freestyle DNS API
  slug: freestyle-sh-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-dns-api-openapi.yml
- filename: freestyle-sh-execute-api-openapi.yml
  format: yaml
  label: Freestyle Execute API
  slug: freestyle-sh-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-execute-api-openapi.yml
- filename: freestyle-sh-git-api-openapi.yml
  format: yaml
  label: Freestyle Git API
  slug: freestyle-sh-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-git-api-openapi.yml
- filename: freestyle-sh-identity-api-openapi.yml
  format: yaml
  label: Freestyle Identity API
  slug: freestyle-sh-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-identity-api-openapi.yml
- filename: freestyle-sh-observability-api-openapi.yml
  format: yaml
  label: Freestyle Observability API
  slug: freestyle-sh-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-observability-api-openapi.yml
- filename: freestyle-sh-web-api-openapi.yml
  format: yaml
  label: Freestyle Web API
  slug: freestyle-sh-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-web-api-openapi.yml
- filename: freestyle-sh-background-requests-api-openapi.yml
  format: yaml
  label: Freestyle Background requests API
  slug: freestyle-sh-background-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-background-requests-api-openapi.yml
- filename: freestyle-sh-filesystem-api-openapi.yml
  format: yaml
  label: Freestyle Filesystem API
  slug: freestyle-sh-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-filesystem-api-openapi.yml
- filename: freestyle-sh-firewall-api-openapi.yml
  format: yaml
  label: Freestyle Firewall API
  slug: freestyle-sh-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-firewall-api-openapi.yml
- filename: freestyle-sh-hardware-api-openapi.yml
  format: yaml
  label: Freestyle Hardware API
  slug: freestyle-sh-hardware-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-hardware-api-openapi.yml
- filename: freestyle-sh-identities-api-openapi.yml
  format: yaml
  label: Freestyle Identities API
  slug: freestyle-sh-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-identities-api-openapi.yml
- filename: freestyle-sh-snapshots-api-openapi.yml
  format: yaml
  label: Freestyle Snapshots API
  slug: freestyle-sh-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-snapshots-api-openapi.yml
- filename: freestyle-sh-tls-api-openapi.yml
  format: yaml
  label: Freestyle TLS API
  slug: freestyle-sh-tls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-tls-api-openapi.yml
- filename: freestyle-sh-tunnels-api-openapi.yml
  format: yaml
  label: Freestyle Tunnels API
  slug: freestyle-sh-tunnels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-tunnels-api-openapi.yml
- filename: freestyle-sh-vms-api-openapi.yml
  format: yaml
  label: Freestyle VMs API
  slug: freestyle-sh-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-vms-api-openapi.yml
- filename: freestyle-sh-vpcs-api-openapi.yml
  format: yaml
  label: Freestyle VPCs API
  slug: freestyle-sh-vpcs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-vpcs-api-openapi.yml
- filename: freestyle-sh-customers-api-openapi.yml
  format: yaml
  label: Freestyle Customers API
  slug: freestyle-sh-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-customers-api-openapi.yml
- filename: freestyle-sh-domains-api-openapi.yml
  format: yaml
  label: Freestyle Domains API
  slug: freestyle-sh-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freestyle-sh/openapi/freestyle-sh-domains-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freestyle.sh
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 05:51:56 2027 GMT
  host: www.freestyle.sh
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 07:05:03 2027 GMT
  host: docs.freestyle.sh
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 18:08:32 2027 GMT
  host: api.freestyle.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Freestyle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freestyle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Freestyle
provider_slug: freestyle-sh
slug: freestyle-sh-domain-security
source_filename: freestyle-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freestyle.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 05:51:56 2027 GMT\n  hsts: null\n- host: docs.freestyle.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:05:03 2027 GMT\n  hsts: false\n- host: api.freestyle.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:08:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: freestyle.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0\
  \ issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freestyle-sh/security/freestyle-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Sandbox
- VMs
- MicroVM
- Version Control
- Code Execution
- JavaScript
- TypeScript
- Serverless
- Hosting
- Developer Tools
- Infrastructure
---
