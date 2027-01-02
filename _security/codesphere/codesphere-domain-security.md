---
api_specs:
- filename: codesphere-clusters-api-openapi.yml
  format: yaml
  label: Codesphere Clusters API
  slug: codesphere-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-clusters-api-openapi.yml
- filename: codesphere-domains-api-openapi.yml
  format: yaml
  label: Codesphere Domains API
  slug: codesphere-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-domains-api-openapi.yml
- filename: codesphere-managed-services-api-openapi.yml
  format: yaml
  label: Codesphere Managed Services API
  slug: codesphere-managed-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-managed-services-api-openapi.yml
- filename: codesphere-metadata-api-openapi.yml
  format: yaml
  label: Codesphere Metadata API
  slug: codesphere-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-metadata-api-openapi.yml
- filename: codesphere-organizations-api-openapi.yml
  format: yaml
  label: Codesphere Organizations API
  slug: codesphere-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-organizations-api-openapi.yml
- filename: codesphere-ssh-api-openapi.yml
  format: yaml
  label: Codesphere Ssh API
  slug: codesphere-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-ssh-api-openapi.yml
- filename: codesphere-teams-api-openapi.yml
  format: yaml
  label: Codesphere Teams API
  slug: codesphere-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-teams-api-openapi.yml
- filename: codesphere-usage-api-openapi.yml
  format: yaml
  label: Codesphere Usage API
  slug: codesphere-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-usage-api-openapi.yml
- filename: codesphere-vault-api-openapi.yml
  format: yaml
  label: Codesphere Vault API
  slug: codesphere-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-vault-api-openapi.yml
- filename: codesphere-workspaces-api-openapi.yml
  format: yaml
  label: Codesphere Workspaces API
  slug: codesphere-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codesphere/openapi/codesphere-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: codesphere.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  2 12:42:33 2027 GMT
  host: codesphere.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 21:09:35 2027 GMT
  host: docs.codesphere.com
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
- cert_expires: Feb 13 22:28:35 2027 GMT
  host: cloud.codesphere.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Codesphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codesphere, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Codesphere
provider_slug: codesphere
slug: codesphere-domain-security
source_filename: codesphere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codesphere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:42:33 2027 GMT\n  hsts: false\n- host: docs.codesphere.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 21:09:35 2027 GMT\n  hsts: false\n- host: cloud.codesphere.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 22:28:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: codesphere.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"\
  pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codesphere/security/codesphere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Cloud
- Deployment
- Developer Tools
- Platform-as-a-Service
- Infrastructure
- Sovereign Cloud
- CI/CD
- Managed Service
---
