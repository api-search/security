---
api_specs:
- filename: threatlocker-application-api-openapi.yml
  format: yaml
  label: ThreatLocker Application API
  slug: threatlocker-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-application-api-openapi.yml
- filename: threatlocker-computer-api-openapi.yml
  format: yaml
  label: ThreatLocker Computer API
  slug: threatlocker-computer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-computer-api-openapi.yml
- filename: threatlocker-computercheckin-api-openapi.yml
  format: yaml
  label: ThreatLocker Computer Checkin API
  slug: threatlocker-computercheckin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-computercheckin-api-openapi.yml
- filename: threatlocker-computergroup-api-openapi.yml
  format: yaml
  label: ThreatLocker Computer Group API
  slug: threatlocker-computergroup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-computergroup-api-openapi.yml
- filename: threatlocker-maintenancemode-api-openapi.yml
  format: yaml
  label: ThreatLocker Maintenance Mode API
  slug: threatlocker-maintenancemode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-maintenancemode-api-openapi.yml
- filename: threatlocker-onlinedevices-api-openapi.yml
  format: yaml
  label: ThreatLocker Online Devices API
  slug: threatlocker-onlinedevices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-onlinedevices-api-openapi.yml
- filename: threatlocker-organization-api-openapi.yml
  format: yaml
  label: ThreatLocker Organization API
  slug: threatlocker-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-organization-api-openapi.yml
- filename: threatlocker-policy-api-openapi.yml
  format: yaml
  label: ThreatLocker Policy API
  slug: threatlocker-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-policy-api-openapi.yml
- filename: threatlocker-report-api-openapi.yml
  format: yaml
  label: ThreatLocker Report API
  slug: threatlocker-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-report-api-openapi.yml
- filename: threatlocker-savesearch-api-openapi.yml
  format: yaml
  label: ThreatLocker Save Search API
  slug: threatlocker-savesearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-savesearch-api-openapi.yml
- filename: threatlocker-scheduledagentaction-api-openapi.yml
  format: yaml
  label: ThreatLocker Scheduled Agent Action API
  slug: threatlocker-scheduledagentaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-scheduledagentaction-api-openapi.yml
- filename: threatlocker-systemaudit-api-openapi.yml
  format: yaml
  label: ThreatLocker System Audit API
  slug: threatlocker-systemaudit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-systemaudit-api-openapi.yml
- filename: threatlocker-tag-api-openapi.yml
  format: yaml
  label: ThreatLocker Tag API
  slug: threatlocker-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-tag-api-openapi.yml
- filename: threatlocker-threatlockerversion-api-openapi.yml
  format: yaml
  label: ThreatLocker Threat Locker Version API
  slug: threatlocker-threatlockerversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-threatlockerversion-api-openapi.yml
- filename: threatlocker-uploadrequest-api-openapi.yml
  format: yaml
  label: ThreatLocker Upload Request API
  slug: threatlocker-uploadrequest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-uploadrequest-api-openapi.yml
- filename: threatlocker-vdihyperv-api-openapi.yml
  format: yaml
  label: ThreatLocker VDI Hyper V API
  slug: threatlocker-vdihyperv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-vdihyperv-api-openapi.yml
- filename: threatlocker-action-log-api-openapi.yml
  format: yaml
  label: ThreatLocker Action Log API
  slug: threatlocker-action-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-action-log-api-openapi.yml
- filename: threatlocker-approval-request-api-openapi.yml
  format: yaml
  label: ThreatLocker Approval Request API
  slug: threatlocker-approval-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/threatlocker/openapi/threatlocker-approval-request-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: threatlocker.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kb.help
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 21 23:59:59 2027 GMT
  host: www.threatlocker.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: threatlocker.kb.help
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: portalapi.threatlocker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ThreatLocker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThreatLocker, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ThreatLocker
provider_slug: threatlocker
slug: threatlocker-domain-security
source_filename: threatlocker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.threatlocker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: false\n- host: threatlocker.kb.help\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: false\n- host: portalapi.threatlocker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: threatlocker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: kb.help\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/threatlocker/security/threatlocker-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cybersecurity
- Zero Trust
- Endpoint Security
- Application-Control
- allowlisting
- Ransomware Prevention
- Privileged Access Management
- Network Access Control
- Managed Detection and Response
- Device Management
- MSP
- Compliance
---
