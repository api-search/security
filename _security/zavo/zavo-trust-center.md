---
certification_count: 2
certifications:
- SOC 2
- ISO 27701
description: ''
kind: trust-center
layout: security
name: Zavo Trust Center
name_suffix: Trust Center
overview: Zavo maintains a public trust center documenting SOC 2 and ISO 27701 compliance.
provider_name: Zavo
provider_slug: zavo
slug: zavo-trust-center
source_filename: zavo-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://trust.zavo.ai/\nurl: https://trust.zavo.ai/\nhost: trust.zavo.ai\nplatform: vanta\nplatform_evidence: The trust center page loads its application assets from assets.vanta.com and is client-rendered.\ncompany: Zavo\nwebsite: https://zavo.ai\ncontact: security@zavo.ai\nframeworks:\n- name: SOC 2\n  source: https://trust.zavo.ai/\n- name: GDPR\n  source: https://trust.zavo.ai/\n- name: ISO 27701\n  source: https://trust.zavo.ai/\ncertifications:\n- SOC 2\n- ISO 27701\nsubprocessors:\n- name: Claude\n  url: https://anthropic.com\n- name: Cloudflare\n  purpose: Cloud monitoring\n  url: cloudflare.com/\n- name: Convex\n  purpose: Engineering\n  url: convex.dev\n- name: GitHub\n  purpose: Version control\n  url: https://github.com\n- name: Google Workspace\n  purpose: Identity provider\n  url: admin.google.com\n- name: Infisical\n  url: https://infisical.com\n- name: Linear\n  purpose: Collaboration\n  url: https://linear.app\n\
  - name: Notion\n  purpose: Collaboration\n  url: https://notion.so\n- name: OpenAI\n  purpose: Engineering\n  url: https://openai.com\ncontrol_categories:\n- name: Infrastructure security\n  controls: 6\n- name: Organizational security\n  controls: 10\n- name: Product security\n  controls: 4\n- name: Internal security procedures\n  controls: 23\n- name: Data and privacy\n  controls: 2\noverview: Zavo maintains a comprehensive security and compliance program to protect customer data across our operations.\ndocument_access: Resources (e.g. Engagement Letter) are listed on trust.zavo.ai/resources; individual reports sit behind Vanta's access-request flow.\nevidence:\n- source: https://trust.zavo.ai/\n  claim: Rendered Vanta trust center lists Compliance - SOC 2, GDPR, ISO 27701 - and control categories.\n- source: https://trust.zavo.ai/subprocessors\n  claim: Rendered subprocessor table lists 9 subprocessors.\nnotes: The trust center is a client-rendered Vanta page (a plain GET returns only\
  \ the shell); content was read with a headless browser render. The page lists the frameworks under Compliance without stating audit type or dates.\n"
source_yaml_url: https://artifacts.apis.io/zavo/security/zavo-trust-center.yml
summary_line: SOC 2, ISO 27701
tags:
- Artificial Intelligence
- AI Evaluation
- Benchmarks
- RLHF
- Training Data
- Voice Agents
- Webhook
trust_url: https://trust.zavo.ai/
---
