---
api_specs:
- filename: oracle-container-engine-add-ons-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Add-ons API
  slug: oracle-container-engine-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-add-ons-api-openapi.yml
- filename: oracle-container-engine-clusters-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Clusters API
  slug: oracle-container-engine-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-clusters-api-openapi.yml
- filename: oracle-container-engine-credentials-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Credentials API
  slug: oracle-container-engine-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-credentials-api-openapi.yml
- filename: oracle-container-engine-node-pools-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Node Pools API
  slug: oracle-container-engine-node-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-node-pools-api-openapi.yml
- filename: oracle-container-engine-virtual-node-pools-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Virtual Node Pools API
  slug: oracle-container-engine-virtual-node-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-virtual-node-pools-api-openapi.yml
- filename: oracle-container-engine-work-requests-api-openapi.yml
  format: yaml
  label: Oracle Container Engine for Kubernetes Work Requests API
  slug: oracle-container-engine-work-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-work-requests-api-openapi.yml
- filename: oracle-container-engine-kubernetes-engine-api-openapi.yml
  format: yaml
  label: Oracle Kubernetes Engine API
  slug: oracle-container-engine-kubernetes-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oracle-container-engine/openapi/oracle-container-engine-kubernetes-engine-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oracle.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - webex
  - zoom
- bimi: false
  caa:
  - 0 issue "symantec.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oraclecloud.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.oracle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: containerengine.us-ashburn-1.oci.oraclecloud.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: docs.oracle.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Oracle Container Engine for Kubernetes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oracle Container Engine for Kubernetes, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Oracle Container Engine for Kubernetes
provider_slug: oracle-container-engine
slug: oracle-container-engine-domain-security
source_filename: oracle-container-engine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: containerengine.us-ashburn-1.oci.oraclecloud.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: null\n- host: docs.oracle.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: oracle.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - webex\n  - zoom\n  mx:\
  \ 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: oraclecloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"symantec.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oracle-container-engine/security/oracle-container-engine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Containers
- Kubernetes
- Oracle
- Container Orchestration
---
