---
api_specs:
- filename: apache-apisix-consumer-groups-api-openapi.yml
  format: yaml
  label: Apache APISIX Consumer Groups API
  slug: apache-apisix-consumer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-consumer-groups-api-openapi.yml
- filename: apache-apisix-consumers-api-openapi.yml
  format: yaml
  label: Apache APISIX Consumers API
  slug: apache-apisix-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-consumers-api-openapi.yml
- filename: apache-apisix-diagnostics-api-openapi.yml
  format: yaml
  label: Apache APISIX Diagnostics API
  slug: apache-apisix-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-diagnostics-api-openapi.yml
- filename: apache-apisix-global-rules-api-openapi.yml
  format: yaml
  label: Apache APISIX Global Rules API
  slug: apache-apisix-global-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-global-rules-api-openapi.yml
- filename: apache-apisix-health-check-api-openapi.yml
  format: yaml
  label: Apache APISIX Health Check API
  slug: apache-apisix-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-health-check-api-openapi.yml
- filename: apache-apisix-introspection-api-openapi.yml
  format: yaml
  label: Apache APISIX Introspection API
  slug: apache-apisix-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-introspection-api-openapi.yml
- filename: apache-apisix-plugin-configs-api-openapi.yml
  format: yaml
  label: Apache APISIX Plugin Configs API
  slug: apache-apisix-plugin-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-plugin-configs-api-openapi.yml
- filename: apache-apisix-plugin-metadata-api-openapi.yml
  format: yaml
  label: Apache APISIX Plugin Metadata API
  slug: apache-apisix-plugin-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-plugin-metadata-api-openapi.yml
- filename: apache-apisix-plugins-api-openapi.yml
  format: yaml
  label: Apache APISIX Plugins API
  slug: apache-apisix-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-plugins-api-openapi.yml
- filename: apache-apisix-protos-api-openapi.yml
  format: yaml
  label: Apache APISIX Protos API
  slug: apache-apisix-protos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-protos-api-openapi.yml
- filename: apache-apisix-routes-api-openapi.yml
  format: yaml
  label: Apache APISIX Routes API
  slug: apache-apisix-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-routes-api-openapi.yml
- filename: apache-apisix-schema-api-openapi.yml
  format: yaml
  label: Apache APISIX Schema API
  slug: apache-apisix-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-schema-api-openapi.yml
- filename: apache-apisix-secrets-api-openapi.yml
  format: yaml
  label: Apache APISIX Secrets API
  slug: apache-apisix-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-secrets-api-openapi.yml
- filename: apache-apisix-services-api-openapi.yml
  format: yaml
  label: Apache APISIX Services API
  slug: apache-apisix-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-services-api-openapi.yml
- filename: apache-apisix-ssl-api-openapi.yml
  format: yaml
  label: Apache APISIX SSL API
  slug: apache-apisix-ssl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-ssl-api-openapi.yml
- filename: apache-apisix-stream-routes-api-openapi.yml
  format: yaml
  label: Apache APISIX Stream Routes API
  slug: apache-apisix-stream-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-stream-routes-api-openapi.yml
- filename: apache-apisix-upstreams-api-openapi.yml
  format: yaml
  label: Apache APISIX Upstreams API
  slug: apache-apisix-upstreams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-apisix/openapi/apache-apisix-upstreams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: apisix.apache.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apache APISIX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache APISIX, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache APISIX
provider_slug: apache-apisix
slug: apache-apisix-domain-security
source_filename: apache-apisix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apisix.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-apisix/security/apache-apisix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- API Gateway
- Cloud-Native
- Kubernetes
- Lua
- NGINX
- Open Source
- Traffic Management
---
