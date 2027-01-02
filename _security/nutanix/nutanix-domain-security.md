---
api_specs:
- filename: nutanix-alerts-api-openapi.yml
  format: yaml
  label: Nutanix Alerts API
  slug: nutanix-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-alerts-api-openapi.yml
- filename: nutanix-categories-api-openapi.yml
  format: yaml
  label: Nutanix Categories API
  slug: nutanix-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-categories-api-openapi.yml
- filename: nutanix-clusters-api-openapi.yml
  format: yaml
  label: Nutanix Clusters API
  slug: nutanix-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-clusters-api-openapi.yml
- filename: nutanix-hosts-api-openapi.yml
  format: yaml
  label: Nutanix Hosts API
  slug: nutanix-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-hosts-api-openapi.yml
- filename: nutanix-images-api-openapi.yml
  format: yaml
  label: Nutanix Images API
  slug: nutanix-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-images-api-openapi.yml
- filename: nutanix-network-security-rules-api-openapi.yml
  format: yaml
  label: Nutanix Network Security Rules API
  slug: nutanix-network-security-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-network-security-rules-api-openapi.yml
- filename: nutanix-projects-api-openapi.yml
  format: yaml
  label: Nutanix Projects API
  slug: nutanix-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-projects-api-openapi.yml
- filename: nutanix-protection-domains-api-openapi.yml
  format: yaml
  label: Nutanix Protection Domains API
  slug: nutanix-protection-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-protection-domains-api-openapi.yml
- filename: nutanix-snapshots-api-openapi.yml
  format: yaml
  label: Nutanix Snapshots API
  slug: nutanix-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-snapshots-api-openapi.yml
- filename: nutanix-storage-containers-api-openapi.yml
  format: yaml
  label: Nutanix Storage Containers API
  slug: nutanix-storage-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-storage-containers-api-openapi.yml
- filename: nutanix-storage-pools-api-openapi.yml
  format: yaml
  label: Nutanix Storage Pools API
  slug: nutanix-storage-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-storage-pools-api-openapi.yml
- filename: nutanix-subnets-api-openapi.yml
  format: yaml
  label: Nutanix Subnets API
  slug: nutanix-subnets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-subnets-api-openapi.yml
- filename: nutanix-virtual-disks-api-openapi.yml
  format: yaml
  label: Nutanix Virtual Disks API
  slug: nutanix-virtual-disks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-virtual-disks-api-openapi.yml
- filename: nutanix-webhooks-api-openapi.yml
  format: yaml
  label: Nutanix Webhooks API
  slug: nutanix-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-webhooks-api-openapi.yml
- filename: nutanix-vms-api-openapi.yml
  format: yaml
  label: Nutanix V Ms API
  slug: nutanix-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nutanix/openapi/nutanix-vms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:security@nutanix.com"
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nutanix.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - notion
  - webex
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nutanix.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.nutanix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: www.nutanix.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.nutanix.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nutanix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nutanix, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nutanix
provider_slug: nutanix
slug: nutanix-domain-security
source_filename: nutanix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nutanix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.nutanix.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nutanix.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nutanix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:security@nutanix.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - notion\n \
  \ - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nutanix.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nutanix/security/nutanix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud Management
- Hyperconverged
- Infrastructure
- Virtualization
- Kubernetes
- Database
- Data Center
---
