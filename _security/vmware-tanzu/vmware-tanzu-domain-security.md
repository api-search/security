---
api_specs:
- filename: vmware-tanzu-authentication-api-openapi.yml
  format: yaml
  label: VMware Tanzu Authentication API
  slug: vmware-tanzu-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware-tanzu/openapi/vmware-tanzu-authentication-api-openapi.yml
- filename: vmware-tanzu-clusters-api-openapi.yml
  format: yaml
  label: VMware Tanzu Clusters API
  slug: vmware-tanzu-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware-tanzu/openapi/vmware-tanzu-clusters-api-openapi.yml
- filename: vmware-tanzu-global-namespaces-api-openapi.yml
  format: yaml
  label: VMware Tanzu Global Namespaces API
  slug: vmware-tanzu-global-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware-tanzu/openapi/vmware-tanzu-global-namespaces-api-openapi.yml
- filename: vmware-tanzu-resource-groups-api-openapi.yml
  format: yaml
  label: VMware Tanzu Resource Groups API
  slug: vmware-tanzu-resource-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware-tanzu/openapi/vmware-tanzu-resource-groups-api-openapi.yml
- filename: vmware-tanzu-tanzu-kubernetes-clusters-api-openapi.yml
  format: yaml
  label: VMware Tanzu Kubernetes Clusters API
  slug: vmware-tanzu-tanzu-kubernetes-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vmware-tanzu/openapi/vmware-tanzu-tanzu-kubernetes-clusters-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vmware.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: www.vmware.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 23:59:59 2027 GMT
  host: docs.vmware.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: prod-2.nsxservicemesh.vmware.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VMware Tanzu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VMware Tanzu, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VMware Tanzu
provider_slug: vmware-tanzu
slug: vmware-tanzu-domain-security
source_filename: vmware-tanzu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vmware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.vmware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 26 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod-2.nsxservicemesh.vmware.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: vmware.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vmware-tanzu/security/vmware-tanzu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud-Native
- Containers
- Enterprise
- Kubernetes
- Multi-Cloud
- Service Mesh
- VMware
---
