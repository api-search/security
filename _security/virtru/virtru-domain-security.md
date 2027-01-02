---
api_specs:
- filename: virtru-authorization-authorizationservice-api-openapi.yml
  format: yaml
  label: Virtru authorization.AuthorizationService API
  slug: virtru-authorization-authorizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-authorization-authorizationservice-api-openapi.yml
- filename: virtru-authorization-v2-authorizationservice-api-openapi.yml
  format: yaml
  label: Virtru authorization.v2.AuthorizationService API
  slug: virtru-authorization-v2-authorizationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-authorization-v2-authorizationservice-api-openapi.yml
- filename: virtru-entityresolution-v2-entityresolutionservice-api-openapi.yml
  format: yaml
  label: Virtru Entityresolution.v2.Entity Resolution Service API
  slug: virtru-entityresolution-v2-entityresolutionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-entityresolution-v2-entityresolutionservice-api-openapi.yml
- filename: virtru-kas-accessservice-api-openapi.yml
  format: yaml
  label: Virtru Kas.Access Service API
  slug: virtru-kas-accessservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-kas-accessservice-api-openapi.yml
- filename: virtru-policy-actions-actionservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.actions.Action Service API
  slug: virtru-policy-actions-actionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-actions-actionservice-api-openapi.yml
- filename: virtru-policy-attributes-attributesservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.attributes.Attributes Service API
  slug: virtru-policy-attributes-attributesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-attributes-attributesservice-api-openapi.yml
- filename: virtru-policy-kasregistry-keyaccessserverregistryservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.kasregistry.Key Access Server Registry Service API
  slug: virtru-policy-kasregistry-keyaccessserverregistryservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-kasregistry-keyaccessserverregistryservice-api-openapi.yml
- filename: virtru-policy-keymanagement-keymanagementservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.keymanagement.Key Management Service API
  slug: virtru-policy-keymanagement-keymanagementservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-keymanagement-keymanagementservice-api-openapi.yml
- filename: virtru-policy-namespaces-namespaceservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.namespaces.Namespace Service API
  slug: virtru-policy-namespaces-namespaceservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-namespaces-namespaceservice-api-openapi.yml
- filename: virtru-policy-obligations-service-api-openapi.yml
  format: yaml
  label: Virtru Policy.obligations.Service API
  slug: virtru-policy-obligations-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-obligations-service-api-openapi.yml
- filename: virtru-policy-registeredresources-registeredresourcesservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.registeredresources.Registered Resources Service API
  slug: virtru-policy-registeredresources-registeredresourcesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-registeredresources-registeredresourcesservice-api-openapi.yml
- filename: virtru-policy-resourcemapping-resourcemappingservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.resourcemapping.Resource Mapping Service API
  slug: virtru-policy-resourcemapping-resourcemappingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-resourcemapping-resourcemappingservice-api-openapi.yml
- filename: virtru-policy-subjectmapping-subjectmappingservice-api-openapi.yml
  format: yaml
  label: Virtru Policy.subjectmapping.Subject Mapping Service API
  slug: virtru-policy-subjectmapping-subjectmappingservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-policy-subjectmapping-subjectmappingservice-api-openapi.yml
- filename: virtru-wellknownconfiguration-wellknownservice-api-openapi.yml
  format: yaml
  label: Virtru Wellknownconfiguration.Well Known Service API
  slug: virtru-wellknownconfiguration-wellknownservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/virtru/openapi/virtru-wellknownconfiguration-wellknownservice-api-openapi.yml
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
  domain: virtru.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opentdf.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 07:13:59 2027 GMT
  host: www.virtru.com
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
- cert_expires: Feb 12 07:40:19 2027 GMT
  host: opentdf.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 21:42:35 2027 GMT
  host: api.virtru.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Virtru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Virtru, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Virtru
provider_slug: virtru
slug: virtru-domain-security
source_filename: virtru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.virtru.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opentdf.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:40:19 2027 GMT\n  hsts: false\n- host: api.virtru.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:42:35 2027 GMT\n  hsts: null\ndomains:\n- domain: virtru.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opentdf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/virtru/security/virtru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Data Security
- Encryption
- Access Control
- Zero Trust
- Privacy
- OpenTDF
- Key Management
---
