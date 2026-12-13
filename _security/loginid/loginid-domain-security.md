---
api_specs:
- filename: loginid-auth-api-openapi.yml
  format: yaml
  label: LoginID Auth API
  slug: loginid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-auth-api-openapi.yml
- filename: loginid-client-events-api-openapi.yml
  format: yaml
  label: LoginID Client Events API
  slug: loginid-client-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-client-events-api-openapi.yml
- filename: loginid-mfa-api-openapi.yml
  format: yaml
  label: LoginID Mfa API
  slug: loginid-mfa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-mfa-api-openapi.yml
- filename: loginid-passkeys-api-openapi.yml
  format: yaml
  label: LoginID Passkeys API
  slug: loginid-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-passkeys-api-openapi.yml
- filename: loginid-reg-api-openapi.yml
  format: yaml
  label: LoginID Reg API
  slug: loginid-reg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-reg-api-openapi.yml
- filename: loginid-tx-api-openapi.yml
  format: yaml
  label: LoginID Tx API
  slug: loginid-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loginid/openapi/loginid-tx-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: loginid.ai
  spf: true
hosts:
- cert_expires: Jan 19 03:27:09 2027 GMT
  host: loginid.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LoginID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LoginID, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LoginID
provider_slug: loginid
slug: loginid-domain-security
source_filename: loginid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loginid.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:27:09 2027 GMT\n  hsts: false\ndomains:\n- domain: loginid.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loginid/security/loginid-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Authentication
- Artificial Intelligence
- Identity
- OAuth
- Security
---
