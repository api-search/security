---
api_specs:
- filename: apache-dubbo-conditionrule-api-openapi.yml
  format: yaml
  label: Apache Dubbo ConditionRule API
  slug: apache-dubbo-conditionrule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-conditionrule-api-openapi.yml
- filename: apache-dubbo-metrics-api-openapi.yml
  format: yaml
  label: Apache Dubbo Metrics API
  slug: apache-dubbo-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-metrics-api-openapi.yml
- filename: apache-dubbo-overriderule-api-openapi.yml
  format: yaml
  label: Apache Dubbo OverrideRule API
  slug: apache-dubbo-overriderule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-overriderule-api-openapi.yml
- filename: apache-dubbo-services-api-openapi.yml
  format: yaml
  label: Apache Dubbo Services API
  slug: apache-dubbo-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-services-api-openapi.yml
- filename: apache-dubbo-tagrule-api-openapi.yml
  format: yaml
  label: Apache Dubbo TagRule API
  slug: apache-dubbo-tagrule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-tagrule-api-openapi.yml
- filename: apache-dubbo-trafficaccesslog-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficAccesslog API
  slug: apache-dubbo-trafficaccesslog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficaccesslog-api-openapi.yml
- filename: apache-dubbo-trafficargument-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficArgument API
  slug: apache-dubbo-trafficargument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficargument-api-openapi.yml
- filename: apache-dubbo-trafficgray-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficGray API
  slug: apache-dubbo-trafficgray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficgray-api-openapi.yml
- filename: apache-dubbo-trafficmock-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficMock API
  slug: apache-dubbo-trafficmock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficmock-api-openapi.yml
- filename: apache-dubbo-trafficregion-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficRegion API
  slug: apache-dubbo-trafficregion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficregion-api-openapi.yml
- filename: apache-dubbo-trafficretry-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficRetry API
  slug: apache-dubbo-trafficretry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficretry-api-openapi.yml
- filename: apache-dubbo-traffictimeout-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficTimeout API
  slug: apache-dubbo-traffictimeout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-traffictimeout-api-openapi.yml
- filename: apache-dubbo-trafficweight-api-openapi.yml
  format: yaml
  label: Apache Dubbo TrafficWeight API
  slug: apache-dubbo-trafficweight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-trafficweight-api-openapi.yml
- filename: apache-dubbo-mock-rules-api-openapi.yml
  format: yaml
  label: Apache Dubbo Mock Rules API
  slug: apache-dubbo-mock-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-dubbo/openapi/apache-dubbo-mock-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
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
  host: dubbo.apache.org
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
name: Apache Dubbo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Dubbo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Dubbo
provider_slug: apache-dubbo
slug: apache-dubbo-domain-security
source_filename: apache-dubbo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dubbo.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-dubbo/security/apache-dubbo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Go
- Java
- Microservices
- Open Source
- RPC
- Service Discovery
- Service Mesh
---
