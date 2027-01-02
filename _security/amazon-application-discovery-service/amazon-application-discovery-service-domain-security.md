---
api_specs:
- filename: amazon-application-discovery-service-agents-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Agents API
  slug: amazon-application-discovery-service-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-agents-api-openapi.yml
- filename: amazon-application-discovery-service-applications-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Applications API
  slug: amazon-application-discovery-service-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-applications-api-openapi.yml
- filename: amazon-application-discovery-service-configurations-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Configurations API
  slug: amazon-application-discovery-service-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-configurations-api-openapi.yml
- filename: amazon-application-discovery-service-exports-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Exports API
  slug: amazon-application-discovery-service-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-exports-api-openapi.yml
- filename: amazon-application-discovery-service-imports-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Imports API
  slug: amazon-application-discovery-service-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-imports-api-openapi.yml
- filename: amazon-application-discovery-service-tags-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Tags API
  slug: amazon-application-discovery-service-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-tags-api-openapi.yml
- filename: amazon-application-discovery-service-operations-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Application Discovery Service Operations API
  slug: amazon-application-discovery-service-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-operations-api-openapi.yml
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
- cert_expires: Apr 26 05:01:14 2027 GMT
  host: docs.aws.amazon.com
  hsts: true
  hsts_max_age: 47304000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 31 01:39:45 2027 GMT
  host: discovery.us-east-1.amazonaws.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Amazon Application Discovery Service Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon Application Discovery Service, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon Application Discovery Service
provider_slug: amazon-application-discovery-service
slug: amazon-application-discovery-service-domain-security
source_filename: amazon-application-discovery-service-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.aws.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 05:01:14 2027 GMT\n  hsts: true\n  hsts_max_age: 47304000\n- host: discovery.us-east-1.amazonaws.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 01:39:45 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: amazonaws.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n\
  \  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon-application-discovery-service/security/amazon-application-discovery-service-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon Application Discovery Service
- Migration
- Discovery
- Infrastructure
- Amazon Web Services
---
