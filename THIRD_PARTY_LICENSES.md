# 第三方开源许可与署名清单（THIRD_PARTY_LICENSES）

- **数据快照**：2026-12-30（GitHub API 只读核验；107 个仓库均已逐一实时复验：107/107 存在、URL 与许可证 107/107 一致）
- **适用范围**：杭电全学院课程资料与生存指南总库（源于 `merelyer/Hangzhou-Dianzi-University-Intelligent-Science-Survival-Guide`）
- **性质说明**：本清单用于合规登记与署名，不构成法律意见；许可证最终以各仓库 `LICENSE` 原文与权利人授权为准。

## 0. 一句话结论

- 本仓库目前 **未复制任何第三方仓库文件：0 个第三方文件入库**；本文件用于登记「允许署名整合的外部仓库清单 + 必须只链接的外部仓库边界」。本仓库自身原创内容采用 **CC-BY-SA-4.0（文档）+ MIT（代码）** 双许可，详见 [LICENSE](LICENSE)。
- 107 个已核验仓库的许可证分布（含 1 个本仓原创主仓 G4 + 106 个外部第三方仓库）：

| 许可证（SPDX） | 数量 | 本库处理 |
| --- | ---: | --- |
| CC-BY-SA-4.0（文档）+ MIT（代码） | 1 | 🏠 原创主仓（本仓 G4，2026-12-30 升级已补充双许可，见 [LICENSE](LICENSE)） |
| MIT | 21 | ✅ 可署名整合（保留 LICENSE 与版权声明） |
| Apache-2.0 | 6 | ✅ 可署名整合（保留 LICENSE / NOTICE，标注修改） |
| CC-BY-4.0 | 1 | ✅ 可署名整合（署名 + 附许可链接 + 注明是否修改） |
| CC-BY-SA-4.0 | 2 | ⚠️ 同协议整合（衍生内容沿用 CC-BY-SA-4.0） |
| MPL-2.0 | 1 | ⚠️ 仅链接（文件级 copyleft，不建议搬运） |
| GPL-3.0 | 3 | ❌ 仅链接（强 copyleft，不混入主库） |
| NOASSERTION（自定义条款） | 1 | ❌ 仅链接（MITNC-1.0 含附加限制，不按 MIT 处理） |
| NONE（无 LICENSE，外部仓库） | 71 | ❌ 仅链接（默认 All rights reserved，**禁止搬运任何文件**） |
| **合计** | **107** | — |

## 1. 许可证判定与复用规则（速查）

> 核心原则：**没有 LICENSE 的仓库默认「保留所有权利」**，公开可见 ≠ 可以复制。许可证只覆盖上传者有权许可的部分——试卷原件、课件 PPT、教材扫描件的著作权可能属于学校、教师或第三方，**即使仓库声明 MIT 也不代表可以搬运这些原件**。

| 许可证（SPDX） | 能否复制 / 改编 | 主要义务 | 本库动作 |
| --- | --- | --- | --- |
| MIT | 可以（代码、文档） | 保留版权声明与许可声明（LICENSE 全文），注明修改 | ✅ 可署名整合清单 |
| Apache-2.0 | 可以 | 保留 LICENSE 与 NOTICE（如有）、标注修改、附专利授权条款 | ✅ 可署名整合清单 |
| CC-BY-4.0 | 可以（文档） | 署名、附许可链接、注明是否修改 | ✅ 可署名整合清单 |
| CC-BY-SA-4.0 | 可以（文档） | 署名 + 相同方式共享（衍生文档须用同一许可） | ⚠️ 同协议整合清单 |
| MPL-2.0 | 可以（文件级 copyleft） | 未修改文件可原样分发；修改过的 MPL 文件须以 MPL 公开 | ⚠️ 仅链接（如确需整合须文件级隔离并保留 MPL 声明） |
| GPL-2.0 / GPL-3.0 | 可以但具传染性 | 衍生作品整体须以同协议开源并提供源码 | ❌ 仅链接（不混入主库） |
| AGPL-3.0 | 可以但网络服务也触发开源义务 | 衍生作品与网络交互须以 AGPL 开源 | ❌ 仅链接 |
| NOASSERTION / 自定义 | 默认不可复制 | 逐字阅读 LICENSE 原文，按最保守处理 | ❌ 仅链接 |
| NONE（无 LICENSE） | **不可以**（All rights reserved） | 无授权即无复制 / 分发 / 改编权 | ❌ 仅链接 + 原创摘要，**仅链不搬** |

**补充红线**

1. 试卷、课件、教材扫描件：无论源仓库什么许可证，一律只链接，除非能确认上传者就是著作权人且明确授权并留档。
2. GitHub 元数据（仓库名、URL、描述、Star、更新时间、License 标识）可用于索引与统计。
3. 原创内容：本仓库原创内容统一采用 **CC-BY-SA-4.0（文档与原创笔记）+ MIT（代码与脚本）** 双许可（详见 [LICENSE](LICENSE)）；学校试卷原件、教材扫描件与教师课件 PPT 不受本协议覆盖。

## 2. 可署名整合清单：MIT / Apache-2.0 / CC-BY-4.0（共 28 个）

> 说明：列入本清单仅代表「许可证允许在署名并保留声明的前提下整合」，**不代表本库已经复制了这些仓库的文件**（当前 0 个第三方文件入库）。今后如需整合，必须在 `NOTICE` / `_meta.yaml` 登记来源、commit、许可证与修改说明，且仍不得搬运试卷原件、课件 PPT、教材扫描件。

### 2.1 MIT（21 个）

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| B1 | [`ChrisChan114514/HDU-PhysicsExperiments2-H-`](https://github.com/ChrisChan114514/HDU-PhysicsExperiments2-H-) | MIT | ★ 21 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B10 | [`ChrisChan114514/HDU-HC-OPL-analogous-circuit`](https://github.com/ChrisChan114514/HDU-HC-OPL-analogous-circuit) | MIT | ★ 7 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B12 | [`ChrisChan114514/HX1006B-MOOC-Lab`](https://github.com/ChrisChan114514/HX1006B-MOOC-Lab) | MIT | ★ 8 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B14 | [`DayDayDreaming/HDU--Digital-circuit-Design`](https://github.com/DayDayDreaming/HDU--Digital-circuit-Design) | MIT | ★ 15 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B15 | [`Zhlee0311/co_lab`](https://github.com/Zhlee0311/co_lab) | MIT | ★ 13 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B16 | [`2bWant2b/HDU_DC_Student_Want`](https://github.com/2bWant2b/HDU_DC_Student_Want) | MIT | ★ 4 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| B19 | [`ChrisChan114514/HDU-HC-OSP-Complex-Variable-Function`](https://github.com/ChrisChan114514/HDU-HC-OSP-Complex-Variable-Function) | MIT | ★ 5 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| C2 | [`camera-2018/hdu-cs-wiki`](https://github.com/camera-2018/hdu-cs-wiki) | MIT | ★ 268 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| C4 | [`XdpCs/HDU-computer-organization`](https://github.com/XdpCs/HDU-computer-organization) | MIT | ★ 64 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| C5 | [`liolok/HDU_CO_Guide`](https://github.com/liolok/HDU_CO_Guide) | MIT | ★ 14 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| C24 | [`AlertPoise/hdu-colab`](https://github.com/AlertPoise/hdu-colab) | MIT | ★ 0 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| C26 | [`L-YZC/fh8862-real-time-video-preview`](https://github.com/L-YZC/fh8862-real-time-video-preview) | MIT | ★ 0 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| F2 | [`g2545420172/hdu_hw_fsk_transceiver`](https://github.com/g2545420172/hdu_hw_fsk_transceiver) | MIT | ★ 0 | [03-通信工程学院](colleges/03-%E9%80%9A%E4%BF%A1%E5%B7%A5%E7%A8%8B%E5%AD%A6%E9%99%A2/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| G1 | [`AttarL/HDU-homework`](https://github.com/AttarL/HDU-homework) | MIT | ★ 0 | [04-自动化学院（人工智能学院）](colleges/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AD%A6%E9%99%A2%EF%BC%88%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I2 | [`LeoAlex0/LaTeX-HDU-Bachelor-Thesis`](https://github.com/LeoAlex0/LaTeX-HDU-Bachelor-Thesis) | MIT | ★ 46 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I3 | [`m13253/LaTeX-HDU-Bachelor-Thesis`](https://github.com/m13253/LaTeX-HDU-Bachelor-Thesis) | MIT | ★ 30 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I4 | [`wennboo/HDU-latex-template-for-master`](https://github.com/wennboo/HDU-latex-template-for-master) | MIT | ★ 22 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I5 | [`xmlu/hduthesis`](https://github.com/xmlu/hduthesis) | MIT | ★ 16 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I6 | [`Solitario119/hdu-thesis-templates`](https://github.com/Solitario119/hdu-thesis-templates) | MIT | ★ 6 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| I12 | [`wennboo/HDU-Automation-School-latex-template-for-bachelor`](https://github.com/wennboo/HDU-Automation-School-latex-template-for-bachelor) | MIT | ★ 1 | [04-自动化学院（人工智能学院）](colleges/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AD%A6%E9%99%A2%EF%BC%88%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |
| J4 | [`hduguide/guide-vue3-demo`](https://github.com/hduguide/guide-vue3-demo) | MIT | ★ 1 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 全文与版权声明；注明是否修改 |

### 2.2 Apache-2.0（6 个）

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| A4 | [`HDU-Course/hdu-term-project-helper`](https://github.com/HDU-Course/hdu-term-project-helper) | Apache-2.0 | ★ 46 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |
| C18 | [`CSharperMantle/hdu2025_deep_learning`](https://github.com/CSharperMantle/hdu2025_deep_learning) | Apache-2.0 | ★ 1 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |
| C19 | [`CSharperMantle/hdu2025_graphics`](https://github.com/CSharperMantle/hdu2025_graphics) | Apache-2.0 | ★ 2 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |
| C22 | [`Sh10rl/hdu2025_computer_system2`](https://github.com/Sh10rl/hdu2025_computer_system2) | Apache-2.0 | ★ 1 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |
| C23 | [`yanqingjun/HDU-NLP-Task`](https://github.com/yanqingjun/HDU-NLP-Task) | Apache-2.0 | ★ 0 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |
| J5 | [`XiaoWang98/Awesome_Hdu`](https://github.com/XiaoWang98/Awesome_Hdu) | Apache-2.0 | ★ 2 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | 保留 LICENSE 与 NOTICE（如有）、版权声明；标注修改；附许可证副本 |

### 2.3 CC-BY-4.0（1 个）

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| A6 | [`imba-tjd/HDUHomework`](https://github.com/imba-tjd/HDUHomework) | CC-BY-4.0 | ★ 31 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 署名原作者、附许可链接、注明是否修改（A6 原仓库要求注明出处） |

## 3. 同协议共享清单：CC-BY-SA-4.0（2 个）

> 义务：署名 + 注明修改 + **衍生文档必须沿用 CC-BY-SA-4.0**。仅作同协议隔离整合，不把内容 ASL/闭源化。

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| C20 | [`CSharperMantle/erke_mgmt`](https://github.com/CSharperMantle/erke_mgmt) | CC-BY-SA-4.0 | ★ 5 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 署名 + 注明修改 + 衍生文档沿用 CC-BY-SA-4.0 |
| C21 | [`CSharperMantle/hdu2025_software_eng_thesis_mgmt`](https://github.com/CSharperMantle/hdu2025_software_eng_thesis_mgmt) | CC-BY-SA-4.0 | ★ 1 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 署名 + 注明修改 + 衍生文档沿用 CC-BY-SA-4.0 |

## 4. 仅链接清单：GPL / MPL / 自定义条款（5 个）

> 以下仓库**不进入可复用清单**，只在校内导航页登记「名称 + 链接 + 覆盖课程 + 内容类型 + Star + 协议 + 摘要」，不复制任何文件。

### 4.1 GPL-3.0（3 个）— 强 copyleft，仅链接

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| B2 | [`moment-NEW/HDU-PHYS`](https://github.com/moment-NEW/HDU-PHYS) | GPL-3.0 | ★ 0 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | ❌ 仅链接：GPL 强 copyleft，不混入主仓库内容 |
| C1 | [`HDU-Course/H-HDU`](https://github.com/HDU-Course/H-HDU) | GPL-3.0 | ★ 305 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | ❌ 仅链接：GPL 强 copyleft，不混入主仓库内容 |
| C11 | [`yujiachen-y/HDU_OS_Assignment_2017_SimpleFileSystem`](https://github.com/yujiachen-y/HDU_OS_Assignment_2017_SimpleFileSystem) | GPL-3.0 | ★ 78 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | ❌ 仅链接：GPL 强 copyleft，不混入主仓库内容 |

### 4.2 MPL-2.0（1 个）— 文件级 copyleft，优先仅链接

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| A14 | [`Dion6850/HDU-fuxiziyong`](https://github.com/Dion6850/HDU-fuxiziyong) | MPL-2.0 | ★ 2 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | ⚠️ 仅链接为主；如确需整合须文件级隔离并保留 MPL 声明 |

### 4.3 NOASSERTION / 自定义条款（1 个）— 仅链接

| 编号 | 仓库（原仓库链接） | 开源协议 | ★ Star | 所在学院页 | 整合 / 署名要求 |
| --- | --- | --- | ---: | --- | --- |
| A1 | [`FengGuanxi/HDU-Experience`](https://github.com/FengGuanxi/HDU-Experience) | NOASSERTION | ★ 905 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) | ❌ 仅链接：自定义 MITNC-1.0（MIT + No Claude License）含附加限制条款，不按普通 MIT 处理 |

## 5. 本仓原创主仓（1 个）与外部无许可证（NONE）仓库「仅链不搬」声明（71 个）

> **关于本仓 G4 的说明**：在 2026-12-30 盘点快照时，本仓 `merelyer/Hangzhou-Dianzi-University-Intelligent-Science-Survival-Guide`（编号 G4）尚未建立 `LICENSE` 文件；**本次 2026-12-30 升级已为本仓统一补充双许可（CC-BY-SA-4.0 文档 + MIT 代码，见 [LICENSE](LICENSE)）**。G4 为本库第一层原创主仓，原有资料 100% 原样保留，因此不再归入外部无协议仓列表，外部无协议仓库精确为 **71 个**（全库 107 仓 = 本仓 G4 1 个 + 外部 106 个）。

### 5.1 本仓原创主仓（1 个，CC-BY-SA-4.0 文档 + MIT 代码）

| 编号 | 仓库（本仓链接） | 开源协议 | ★ Star | 所在学院页 | 说明 |
| --- | --- | --- | ---: | --- | --- |
| G4 | [`merelyer/Hangzhou-Dianzi-University-Intelligent-Science-Survival-Guide`](https://github.com/merelyer/Hangzhou-Dianzi-University-Intelligent-Science-Survival-Guide) | CC-BY-SA-4.0 + MIT | ★ 1 | [04-自动化学院（人工智能学院）](colleges/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AD%A6%E9%99%A2%EF%BC%88%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) | 🏠 原创主仓（2026-12-30 升级已补充双许可，见 [LICENSE](LICENSE)） |

### 5.2 外部无许可证（NONE）仓库「仅链不搬」清单（71 个）

> **声明**：以下 71 个外部第三方仓库经 GitHub API 核验未检测到 LICENSE 文件（SPDX: NONE），依《伯尔尼公约》与 GitHub 服务条款默认 **保留所有权利（All rights reserved）**。本库对它们**只做导航索引**——仅收录仓库名、URL、覆盖课程、内容类型、Star、协议标识与原创 1–2 句摘要，**不复制、不下载、不打包、不改写、不转存任何试卷 / PDF / 代码 / 课件文件**。

| 编号 | 仓库（原仓库链接） | ★ Star | 所在学院页 |
| --- | --- | ---: | --- |
| A2 | [`HDU-Course/HDU-FinalExamPaper`](https://github.com/HDU-Course/HDU-FinalExamPaper) | ★ 239 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| A3 | [`HDU-Course/HDU-Final-Exam`](https://github.com/HDU-Course/HDU-Final-Exam) | ★ 46 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| A5 | [`Fo01/Hduer-Help-Hduer`](https://github.com/Fo01/Hduer-Help-Hduer) | ★ 30 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| A7 | [`ClericYi/HDU`](https://github.com/ClericYi/HDU) | ★ 43 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| A8 | [`JackChanel/HDU_QuickLearner`](https://github.com/JackChanel/HDU_QuickLearner) | ★ 13 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| A9 | [`JJJerryKing/hdu`](https://github.com/JJJerryKing/hdu) | ★ 8 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| A10 | [`LeeLee212/HDU_Final_test`](https://github.com/LeeLee212/HDU_Final_test) | ★ 2 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| A11 | [`rain-er010/hangzhoudianzikejidaxue_Course_Materials`](https://github.com/rain-er010/hangzhoudianzikejidaxue_Course_Materials) | ★ 0 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| A12 | [`kusoxing/HDU-exam`](https://github.com/kusoxing/HDU-exam) | ★ 2 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| A13 | [`luoboshe0129-sudo/HDU-Final-Exam-Papers-of-Hangzhou-Dianzi-University`](https://github.com/luoboshe0129-sudo/HDU-Final-Exam-Papers-of-Hangzhou-Dianzi-University) | ★ 0 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B3 | [`Larry-zx/HDU_Marx`](https://github.com/Larry-zx/HDU_Marx) | ★ 2 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B4 | [`DivinE716/hdu-mayuan-quiz-platform`](https://github.com/DivinE716/hdu-mayuan-quiz-platform) | ★ 0 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B5 | [`yuzezi/HDU---Computational-Theory-and-Applied-Mathematics`](https://github.com/yuzezi/HDU---Computational-Theory-and-Applied-Mathematics) | ★ 1 | [09-数学科学学院](colleges/09-%E6%95%B0%E5%AD%A6%E7%A7%91%E5%AD%A6%E5%AD%A6%E9%99%A2/README.md) |
| B6 | [`yunyancuo/hdu-matrix-analysis-review`](https://github.com/yunyancuo/hdu-matrix-analysis-review) | ★ 0 | [09-数学科学学院](colleges/09-%E6%95%B0%E5%AD%A6%E7%A7%91%E5%AD%A6%E5%AD%A6%E9%99%A2/README.md) |
| B7 | [`yunyancuo/hdu-linear-systems-review`](https://github.com/yunyancuo/hdu-linear-systems-review) | ★ 0 | [09-数学科学学院](colleges/09-%E6%95%B0%E5%AD%A6%E7%A7%91%E5%AD%A6%E5%AD%A6%E9%99%A2/README.md) |
| B8 | [`yunyancuo/hdu-embedded-rtos-review`](https://github.com/yunyancuo/hdu-embedded-rtos-review) | ★ 0 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B9 | [`yunyancuo/hdu-academic-writing-review`](https://github.com/yunyancuo/hdu-academic-writing-review) | ★ 0 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B11 | [`ChrisChan114514/HDU-digital-electricity-experiment-open-source`](https://github.com/ChrisChan114514/HDU-digital-electricity-experiment-open-source) | ★ 21 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| B13 | [`Zhlee0311/dc_lab`](https://github.com/Zhlee0311/dc_lab) | ★ 26 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| B17 | [`hjs557523/Signal-and-system-experiments`](https://github.com/hjs557523/Signal-and-system-experiments) | ★ 8 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| B18 | [`hjs557523/Computer-experiments-on-EDA`](https://github.com/hjs557523/Computer-experiments-on-EDA) | ★ 4 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| C3 | [`HDU-Course/HDU-CSLab`](https://github.com/HDU-Course/HDU-CSLab) | ★ 3 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C6 | [`jking412/hdu-riscv32`](https://github.com/jking412/hdu-riscv32) | ★ 30 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C7 | [`hjs557523/Computer-Experiment-on-the-principle-of-computer-composition`](https://github.com/hjs557523/Computer-Experiment-on-the-principle-of-computer-composition) | ★ 45 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C8 | [`hjs557523/Computer-experiment-on-Data-Structure`](https://github.com/hjs557523/Computer-experiment-on-Data-Structure) | ★ 15 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C9 | [`hjs557523/The-homework-of-Introduction-to-artificial-intelligence`](https://github.com/hjs557523/The-homework-of-Introduction-to-artificial-intelligence) | ★ 25 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C10 | [`leslievan/Operator_System`](https://github.com/leslievan/Operator_System) | ★ 72 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C12 | [`CelestialMelody/HDU-OS-LAB`](https://github.com/CelestialMelody/HDU-OS-LAB) | ★ 15 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C13 | [`WeizhongQiu/HDU-CompilersLabs`](https://github.com/WeizhongQiu/HDU-CompilersLabs) | ★ 15 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C14 | [`fenglan12/HDU_ComputerNetworkExperiment`](https://github.com/fenglan12/HDU_ComputerNetworkExperiment) | ★ 8 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C15 | [`gaga0714/HDU-COD`](https://github.com/gaga0714/HDU-COD) | ★ 8 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C16 | [`Cookiesukaze/hdu_homework_store`](https://github.com/Cookiesukaze/hdu_homework_store) | ★ 4 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C17 | [`heiheiha09/HDUCS2023`](https://github.com/heiheiha09/HDUCS2023) | ★ 1 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| C25 | [`w0nderful-yzh/comp-org-review-assistant`](https://github.com/w0nderful-yzh/comp-org-review-assistant) | ★ 2 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D1 | [`HDU-Course/HDU-kinoko-courses`](https://github.com/HDU-Course/HDU-kinoko-courses) | ★ 47 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D2 | [`WNN6231/HDU-CyberSecurityTechnology`](https://github.com/WNN6231/HDU-CyberSecurityTechnology) | ★ 0 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D3 | [`ChenSiny/Hdu_Course_Record`](https://github.com/ChenSiny/Hdu_Course_Record) | ★ 0 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D4 | [`JackyIsInavailable/mimaxue`](https://github.com/JackyIsInavailable/mimaxue) | ★ 2 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D5 | [`Yang9999999/HDU-Crypto`](https://github.com/Yang9999999/HDU-Crypto) | ★ 0 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D6 | [`bin233github/-`](https://github.com/bin233github/-) | ★ 0 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| D7 | [`Tender-Su/Cryptography`](https://github.com/Tender-Su/Cryptography) | ★ 1 | [06-网络空间安全学院（浙江保密学院）](colleges/06-%E7%BD%91%E7%BB%9C%E7%A9%BA%E9%97%B4%E5%AE%89%E5%85%A8%E5%AD%A6%E9%99%A2%EF%BC%88%E6%B5%99%E6%B1%9F%E4%BF%9D%E5%AF%86%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| E1 | [`ChrisChan114514/HDU-HC-OSP-EE-Virtual-Simulation`](https://github.com/ChrisChan114514/HDU-HC-OSP-EE-Virtual-Simulation) | ★ 8 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) |
| E2 | [`ChrisChan114514/HDU-HC-OSP-Electromagnetic-Field-Experiment`](https://github.com/ChrisChan114514/HDU-HC-OSP-Electromagnetic-Field-Experiment) | ★ 0 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) |
| E3 | [`ChrisChan114514/HDU-EE-Professional-Practice-II-NFC-System`](https://github.com/ChrisChan114514/HDU-EE-Professional-Practice-II-NFC-System) | ★ 4 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| E4 | [`ChrisChan114514/HDU-HC-OSP-Digital-Signal-Processing-Course-Design`](https://github.com/ChrisChan114514/HDU-HC-OSP-Digital-Signal-Processing-Course-Design) | ★ 4 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) |
| E5 | [`ChrisChan114514/HDU_HonerCollege_MyViews_2024`](https://github.com/ChrisChan114514/HDU_HonerCollege_MyViews_2024) | ★ 5 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) |
| E6 | [`HDURFer/hdu-course-reviews`](https://github.com/HDURFer/hdu-course-reviews) | ★ 0 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| E7 | [`HDURFer/electromagnetic-fields-and-waves`](https://github.com/HDURFer/electromagnetic-fields-and-waves) | ★ 0 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| E8 | [`KenSporger/DataMonitorSlave`](https://github.com/KenSporger/DataMonitorSlave) | ★ 2 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| E9 | [`KenSporger/DataMonitorHost`](https://github.com/KenSporger/DataMonitorHost) | ★ 1 | [02-电子信息学院](colleges/02-%E7%94%B5%E5%AD%90%E4%BF%A1%E6%81%AF%E5%AD%A6%E9%99%A2/README.md) |
| F1 | [`HDU-Course/HDU_Communication_Engineering_Learning_Materials`](https://github.com/HDU-Course/HDU_Communication_Engineering_Learning_Materials) | ★ 10 | [03-通信工程学院](colleges/03-%E9%80%9A%E4%BF%A1%E5%B7%A5%E7%A8%8B%E5%AD%A6%E9%99%A2/README.md) |
| F3 | [`tk24412/hdu-The-fifth-data-structure-experiment-`](https://github.com/tk24412/hdu-The-fifth-data-structure-experiment-) | ★ 0 | [03-通信工程学院](colleges/03-%E9%80%9A%E4%BF%A1%E5%B7%A5%E7%A8%8B%E5%AD%A6%E9%99%A2/README.md) |
| F4 | [`ChrisChan114514/Latex-HDUBeamer001-CommunicationCourse`](https://github.com/ChrisChan114514/Latex-HDUBeamer001-CommunicationCourse) | ★ 0 | [03-通信工程学院](colleges/03-%E9%80%9A%E4%BF%A1%E5%B7%A5%E7%A8%8B%E5%AD%A6%E9%99%A2/README.md) |
| G2 | [`mm1ord/HDU-`](https://github.com/mm1ord/HDU-) | ★ 2 | [04-自动化学院（人工智能学院）](colleges/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AD%A6%E9%99%A2%EF%BC%88%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| G3 | [`HDU-CSHonor/CSHonor-Courses`](https://github.com/HDU-CSHonor/CSHonor-Courses) | ★ 1 | [16-卓越学院](colleges/16-%E5%8D%93%E8%B6%8A%E5%AD%A6%E9%99%A2/README.md) |
| G5 | [`c-zheng-coder/hdu-detection-estimation-notes`](https://github.com/c-zheng-coder/hdu-detection-estimation-notes) | ★ 0 | [04-自动化学院（人工智能学院）](colleges/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E5%AD%A6%E9%99%A2%EF%BC%88%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| H1 | [`liangzilixueha/HDU-Digital-Media-Technology`](https://github.com/liangzilixueha/HDU-Digital-Media-Technology) | ★ 48 | [15-数字媒体与文法学院](colleges/15-%E6%95%B0%E5%AD%97%E5%AA%92%E4%BD%93%E4%B8%8E%E6%96%87%E6%B3%95%E5%AD%A6%E9%99%A2/README.md) |
| I1 | [`myhsia/hduthesis`](https://github.com/myhsia/hduthesis) | ★ 64 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| I7 | [`dcpnonstop/HDUthesis`](https://github.com/dcpnonstop/HDUthesis) | ★ 27 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| I8 | [`hduffddybz/HDU-thesis`](https://github.com/hduffddybz/HDU-thesis) | ★ 22 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| I9 | [`ydar95/HDU-Master-Thesis-Latex`](https://github.com/ydar95/HDU-Master-Thesis-Latex) | ★ 3 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| I10 | [`woshiluo/hdu-report-typst`](https://github.com/woshiluo/hdu-report-typst) | ★ 5 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| I11 | [`wennboo/HDU-opening-experimental-report`](https://github.com/wennboo/HDU-opening-experimental-report) | ★ 5 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J1 | [`ztygalaxy/Hello_HDU`](https://github.com/ztygalaxy/Hello_HDU) | ★ 708 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J2 | [`hduhelp/hdu-wiki`](https://github.com/hduhelp/hdu-wiki) | ★ 8 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J3 | [`moonsilver-1/hdu-wiki-frontend`](https://github.com/moonsilver-1/hdu-wiki-frontend) | ★ 7 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J6 | [`HanochShi/HDU_Interview`](https://github.com/HanochShi/HDU_Interview) | ★ 20 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J7 | [`lambdacat94/HDUDS`](https://github.com/lambdacat94/HDUDS) | ★ 18 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| J8 | [`Lenvia/OJ_notes`](https://github.com/Lenvia/OJ_notes) | ★ 1 | [00-公共基础课](colleges/00-%E5%85%AC%E5%85%B1%E5%9F%BA%E7%A1%80%E8%AF%BE/README.md) |
| K1 | [`NoAXI/NoAXI-LoongArch-CPU`](https://github.com/NoAXI/NoAXI-LoongArch-CPU) | ★ 26 | [05-计算机学院（软件学院）](colleges/05-%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E9%99%A2%EF%BC%88%E8%BD%AF%E4%BB%B6%E5%AD%A6%E9%99%A2%EF%BC%89/README.md) |
| K2 | [`BlackGanglion/HDU-Accounting-System-Install`](https://github.com/BlackGanglion/HDU-Accounting-System-Install) | ★ 0 | [13-会计学院](colleges/13-%E4%BC%9A%E8%AE%A1%E5%AD%A6%E9%99%A2/README.md) |

按页面分组（便于核对）： 

- **00 公共基础课（全校通用）**（20 个）：A3、A5、A13、B3、B4、B8、B9、B13、I1、I7、I8、I9、I10、I11、J1、J2、J3、J6、J7、J8
- **02 电子信息学院**（10 个）：A10、A11、B11、B17、B18、E3、E6、E7、E8、E9
- **03 通信工程学院**（3 个）：F1、F3、F4
- **04 自动化学院（人工智能学院）**（2 个）：G2、G5（另含本仓原创主仓 G4，已升级补充双许可）
- **05 计算机学院（软件学院）**（19 个）：A2、A7、A8、A9、A12、C3、C6、C7、C8、C9、C10、C12、C13、C14、C15、C16、C17、C25、K1
- **06 网络空间安全学院（浙江保密学院）**（7 个）：D1、D2、D3、D4、D5、D6、D7
- **09 数学科学学院**（3 个）：B5、B6、B7
- **13 会计学院**（1 个）：K2
- **15 数字媒体与文法学院**（1 个）：H1
- **16 卓越学院**（5 个）：E1、E2、E4、E5、G3

## 6. 标准署名格式（今后整合时照抄）

### 6.1 通用文字署名（页内 / NOTICE 均可）

```text
原始仓库：owner/repo（https://github.com/owner/repo）
License: MIT（或 Apache-2.0 / CC-BY-4.0 / CC-BY-SA-4.0）
获取 commit: <完整或前 12 位 commit sha>
获取日期：YYYY-MM-DD
修改说明：未修改 / 仅整理目录 / 补充了中文注释（据实填写）
```

### 6.2 Markdown 页内署名块

```markdown
> 来源：[owner/repo](https://github.com/owner/repo) · License: [MIT](../LICENSES/MIT-owner-repo.txt) · commit: `abc123def456` · 获取日期：YYYY-MM-DD · 修改说明：未修改
```

### 6.3 整合目录元数据（建议随目录提交）

```yaml
source_repo: owner/repo
source_url: https://github.com/owner/repo
source_commit: <commit-sha>
source_path: <原仓库中的目录/文件路径>
license: MIT
copied_at: YYYY-MM-DD
copied_by: <github-handle>
modifications: 仅补充目录说明，未修改源代码
```

### 6.4 MIT / Apache-2.0 / CC-BY / CC-BY-SA 各自要点

| 许可证 | 必须保留 | 是否需注明修改 | 衍生作品许可证 |
| --- | --- | --- | --- |
| MIT | 版权声明 + MIT 许可全文 | 是（惯例要求） | 任意 |
| Apache-2.0 | 版权声明 + LICENSE + NOTICE（如有） | 是（显著标注） | 任意（需附许可副本） |
| CC-BY-4.0 | 原作者署名 + 许可链接 | 是 | 任意 |
| CC-BY-SA-4.0 | 原作者署名 + 许可链接 | 是 | **必须 CC-BY-SA-4.0** |

## 7. 维护与复核

- 每季度复核一次许可证（原作者可能变更协议）；发现变更立即按新协议调整该仓库的处理方式。
- 新增外部仓库：先由 `gh api repos/{owner}/{repo}` 确认 `license.spdx_id`，再登记到对应学院页与 `THIRD_PARTY_LICENSES.md`。
- 侵权投诉 / 下架：见仓库根 `README.md` 声明与 [CONTRIBUTING.md](CONTRIBUTING.md)，72 小时内响应，7 日内删除或断开链接。
