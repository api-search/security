---
api_specs:
- filename: cyberark-identity-authentication-api-openapi.yml
  format: yaml
  label: CyberArk Identity Authentication API
  slug: cyberark-identity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-authentication-api-openapi.yml
- filename: cyberark-identity-cdirectoryservice-api-openapi.yml
  format: yaml
  label: CyberArk Identity CDirectoryService API
  slug: cyberark-identity-cdirectoryservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-cdirectoryservice-api-openapi.yml
- filename: cyberark-identity-extdata-api-openapi.yml
  format: yaml
  label: CyberArk Identity ExtData API
  slug: cyberark-identity-extdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-extdata-api-openapi.yml
- filename: cyberark-identity-org-api-openapi.yml
  format: yaml
  label: CyberArk Identity Org API
  slug: cyberark-identity-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-org-api-openapi.yml
- filename: cyberark-identity-scim-api-openapi.yml
  format: yaml
  label: CyberArk Identity SCIM API
  slug: cyberark-identity-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-scim-api-openapi.yml
- filename: cyberark-identity-usermgmt-api-openapi.yml
  format: yaml
  label: CyberArk Identity UserMgmt API
  slug: cyberark-identity-usermgmt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-usermgmt-api-openapi.yml
- filename: cyberark-identity-oauth-api-openapi.yml
  format: yaml
  label: CyberArk Identity O Auth API
  slug: cyberark-identity-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberark-identity/openapi/cyberark-identity-oauth-api-openapi.yml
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
  domain: cyberark.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cyberark.cloud
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 14:34:58 2027 GMT
  host: www.cyberark.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 14:34:58 2027 GMT
  host: api-docs-identity.cyberark.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: <tenant>.id.cyberark.cloud
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CyberArk Identity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CyberArk Identity, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CyberArk Identity
provider_slug: cyberark-identity
slug: cyberark-identity-domain-security
source_filename: cyberark-identity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cyberark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs-identity.cyberark.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:34:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: <tenant>.id.cyberark.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: cyberark.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cyberark.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cyberark-identity/security/cyberark-identity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity
- Identity and Access Management
- SSO
- Multi-Factor Authentication
- OAuth
- Zero Trust
- Authentication
---
