---
api_specs:
- filename: apollo-config-apps-api-openapi.yml
  format: yaml
  label: Apollo Config Apps API
  slug: apollo-config-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-config/openapi/apollo-config-apps-api-openapi.yml
- filename: apollo-config-clusters-api-openapi.yml
  format: yaml
  label: Apollo Config Clusters API
  slug: apollo-config-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-config/openapi/apollo-config-clusters-api-openapi.yml
- filename: apollo-config-items-api-openapi.yml
  format: yaml
  label: Apollo Config Items API
  slug: apollo-config-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-config/openapi/apollo-config-items-api-openapi.yml
- filename: apollo-config-namespaces-api-openapi.yml
  format: yaml
  label: Apollo Config Namespaces API
  slug: apollo-config-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-config/openapi/apollo-config-namespaces-api-openapi.yml
- filename: apollo-config-releases-api-openapi.yml
  format: yaml
  label: Apollo Config Releases API
  slug: apollo-config-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apollo-config/openapi/apollo-config-releases-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - apolloconfig.github.io.
  - 0 issue "sectigo.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  - 0 issue "digicert.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: apolloconfig.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 26 00:58:24 2027 GMT
  host: www.apolloconfig.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apollo Config Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apollo Config, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Apollo Config
provider_slug: apollo-config
slug: apollo-config-domain-security
source_filename: apollo-config-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apolloconfig.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:58:24 2027 GMT\n  hsts: false\ndomains:\n- domain: apolloconfig.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - apolloconfig.github.io.\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apollo-config/security/apollo-config-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Apache 2.0
- Configuration Management
- Ctrip
- Distributed Systems
- Java
- Microservices
- Open Source
- Real-Time Configuration
---
