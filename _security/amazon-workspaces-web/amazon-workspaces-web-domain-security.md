---
api_specs:
- filename: amazon-workspaces-web-portals-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Portals API
  slug: amazon-workspaces-web-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-portals-api-openapi.yml
- filename: amazon-workspaces-web-tags-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Tags API
  slug: amazon-workspaces-web-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-tags-api-openapi.yml
- filename: amazon-workspaces-web-browser-settings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Browser Settings API
  slug: amazon-workspaces-web-browser-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-browser-settings-api-openapi.yml
- filename: amazon-workspaces-web-identity-providers-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Identity Providers API
  slug: amazon-workspaces-web-identity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-identity-providers-api-openapi.yml
- filename: amazon-workspaces-web-ip-access-settings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Ip Access Settings API
  slug: amazon-workspaces-web-ip-access-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-ip-access-settings-api-openapi.yml
- filename: amazon-workspaces-web-network-settings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Network Settings API
  slug: amazon-workspaces-web-network-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-network-settings-api-openapi.yml
- filename: amazon-workspaces-web-portal-idp-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Portal Idp API
  slug: amazon-workspaces-web-portal-idp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-portal-idp-api-openapi.yml
- filename: amazon-workspaces-web-trust-stores-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Trust Stores API
  slug: amazon-workspaces-web-trust-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-trust-stores-api-openapi.yml
- filename: amazon-workspaces-web-user-access-logging-settings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web User Access Logging Settings API
  slug: amazon-workspaces-web-user-access-logging-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-user-access-logging-settings-api-openapi.yml
- filename: amazon-workspaces-web-user-settings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web User Settings API
  slug: amazon-workspaces-web-user-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-user-settings-api-openapi.yml
- filename: amazon-workspaces-web-dataprotectionsettings-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Workspaces Web Dataprotectionsettings API
  slug: amazon-workspaces-web-dataprotectionsettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-dataprotectionsettings-api-openapi.yml
- filename: amazon-workspaces-web-operations-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Workspaces Web Operations API
  slug: amazon-workspaces-web-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-operations-api-openapi.yml
- filename: amazon-workspaces-web-sessionloggers-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Workspaces Web Sessionloggers API
  slug: amazon-workspaces-web-sessionloggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-sessionloggers-api-openapi.yml
- filename: amazon-workspaces-web-sessions-api-openapi.yml
  format: yaml
  label: Amazon WorkSpaces Web Workspaces Web Sessions API
  slug: amazon-workspaces-web-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-workspaces-web/openapi/amazon-workspaces-web-sessions-api-openapi.yml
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
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: amazonaws.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: workspaces-web.amazonaws.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon WorkSpaces Web Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon WorkSpaces Web, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon WorkSpaces Web
provider_slug: amazon-workspaces-web
slug: amazon-workspaces-web-domain-security
source_filename: amazon-workspaces-web-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aws.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: workspaces-web.amazonaws.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-workspaces-web/security/amazon-workspaces-web-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Web Services
- End User Computing
- Secure Browser
- Virtual Desktop
- Zero Trust
---
