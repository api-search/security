---
api_specs:
- filename: ping-identity-configuration-management-api-openapi.yml
  format: yaml
  label: Ping Identity Configuration Management API
  slug: ping-identity-configuration-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-configuration-management-api-openapi.yml
- filename: ping-identity-davinci-admin-application-flow-policies-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Application Flow Policies API
  slug: ping-identity-davinci-admin-application-flow-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-application-flow-policies-api-openapi.yml
- filename: ping-identity-davinci-admin-applications-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Applications API
  slug: ping-identity-davinci-admin-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-applications-api-openapi.yml
- filename: ping-identity-davinci-admin-connector-instances-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Connector Instances API
  slug: ping-identity-davinci-admin-connector-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-connector-instances-api-openapi.yml
- filename: ping-identity-davinci-admin-connectors-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Connectors API
  slug: ping-identity-davinci-admin-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-connectors-api-openapi.yml
- filename: ping-identity-davinci-admin-flow-versions-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Flow Versions API
  slug: ping-identity-davinci-admin-flow-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-flow-versions-api-openapi.yml
- filename: ping-identity-davinci-admin-flows-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Flows API
  slug: ping-identity-davinci-admin-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-flows-api-openapi.yml
- filename: ping-identity-davinci-admin-variables-api-openapi.yml
  format: yaml
  label: Ping Identity DaVinci Admin Variables API
  slug: ping-identity-davinci-admin-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-davinci-admin-variables-api-openapi.yml
- filename: ping-identity-environments-api-openapi.yml
  format: yaml
  label: Ping Identity Environments API
  slug: ping-identity-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-environments-api-openapi.yml
- filename: ping-identity-flow-policies-api-openapi.yml
  format: yaml
  label: Ping Identity Flow Policies API
  slug: ping-identity-flow-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-flow-policies-api-openapi.yml
- filename: ping-identity-total-identities-api-openapi.yml
  format: yaml
  label: Ping Identity Total Identities API
  slug: ping-identity-total-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ping-identity/openapi/ping-identity-total-identities-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pingidentity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
  - twilio
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 iodef "mailto:sitereliability@pingidentity.com"
  - 0 issue "amazonaws.com"
  - 0 issue "pki.goog"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pingone.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 14 16:36:32 2027 GMT
  host: www.pingidentity.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: apidocs.pingidentity.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  1 13:07:35 2027 GMT
  host: api.pingone.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ping Identity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ping Identity, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ping Identity
provider_slug: ping-identity
slug: ping-identity-domain-security
source_filename: ping-identity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.pingidentity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 16:36:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: apidocs.pingidentity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: api.pingone.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 13:07:35 2027 GMT\n  hsts: null\ndomains:\n- domain: pingidentity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: pingone.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 iodef \"mailto:sitereliability@pingidentity.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ping-identity/security/ping-identity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- Authentication
- Authorization
- SSO
- MFA
- Identity Federation
- OpenID Connect
- Identity and Access Management
---
