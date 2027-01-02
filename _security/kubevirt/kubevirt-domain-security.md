---
api_specs:
- filename: kubevirt-storageprofiles-api-openapi.yml
  format: yaml
  label: KubeVirt StorageProfiles API
  slug: kubevirt-storageprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-storageprofiles-api-openapi.yml
- filename: kubevirt-virtualmachineinstancemigrations-api-openapi.yml
  format: yaml
  label: KubeVirt VirtualMachineInstanceMigrations API
  slug: kubevirt-virtualmachineinstancemigrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-virtualmachineinstancemigrations-api-openapi.yml
- filename: kubevirt-virtualmachineinstances-api-openapi.yml
  format: yaml
  label: KubeVirt VirtualMachineInstances API
  slug: kubevirt-virtualmachineinstances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-virtualmachineinstances-api-openapi.yml
- filename: kubevirt-vmconsole-api-openapi.yml
  format: yaml
  label: KubeVirt VMConsole API
  slug: kubevirt-vmconsole-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-vmconsole-api-openapi.yml
- filename: kubevirt-vmlifecycle-api-openapi.yml
  format: yaml
  label: KubeVirt VMLifecycle API
  slug: kubevirt-vmlifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-vmlifecycle-api-openapi.yml
- filename: kubevirt-data-sources-api-openapi.yml
  format: yaml
  label: KubeVirt Data Sources API
  slug: kubevirt-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-data-sources-api-openapi.yml
- filename: kubevirt-data-volumes-api-openapi.yml
  format: yaml
  label: KubeVirt Data Volumes API
  slug: kubevirt-data-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-data-volumes-api-openapi.yml
- filename: kubevirt-virtual-machines-api-openapi.yml
  format: yaml
  label: KubeVirt Virtual Machines API
  slug: kubevirt-virtual-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubevirt/openapi/kubevirt-virtual-machines-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kubevirt.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 18:16:21 2027 GMT
  host: kubevirt.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KubeVirt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KubeVirt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: KubeVirt
provider_slug: kubevirt
slug: kubevirt-domain-security
source_filename: kubevirt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kubevirt.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 18:16:21 2027 GMT\n  hsts: false\ndomains:\n- domain: kubevirt.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kubevirt/security/kubevirt-domain-security.yml
summary_line: TLSv1.3
tags:
- Cloud-Native
- Incubating
- Kubernetes
- Migration
- Virtual Machines
- Virtualization
---
