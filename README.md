# json-data — E4/E6/E7 历史 JSON 产物永久归档

本仓永久保存 E4/E6/E7 每日/盘中/年度变量的历史 JSON 产物（按日期/版本，原样保留）。
三个工作产物仓（`e7-crypto-1d-annual-data`、`e6-crypto-1h-annual-data`、`e4-market47-data`）
只保留最新一份便于端上/脚本读取；旧产物由发布脚本在每次发布新产物后自动移入本仓，
归档失败不影响当日正式产物发布。不再按 120 天/48 条保留期删除历史。

## 目录结构（按来源仓保留原始相对路径）

```text
e7-crypto-1d-annual-data/
  daily/<YYYYMMDD>.json
  variables/annual_base_v1/<rule_fingerprint>/annual_variables.json   # 被替换的旧版本
e6-crypto-1h-annual-data/
  daily/<YYYYMMDD>.json
  intraday/snapshots/<YYYYMMDDTHHMMZ>.json
  variables/annual_base_v1/<rule_fingerprint>/annual_variables.json   # 被替换的旧版本
e4-market47-data/
  daily/<YYYY-MM-DD>.json
  daily/<YYYY-MM-DD>.json.gz
  out/2026-12-16.json          # 旧布局产物（2026-12-28 从 git 历史恢复）
  out/latest.json              # 旧布局指针（2026-12-28 从 git 历史恢复）
archive_manifest.json          # 逐文件索引：来源仓/来源提交/sha256/bytes/是否从历史恢复
```

## 校验

`archive_manifest.json` 的 `files[]` 给出每个归档文件相对本仓根目录的 `archive_path`、
`sha256`、`bytes`、`source_repo`、`source_path`、`source_commit`；`restored_from_history=true`
表示该文件是 2026-12-28 从来源仓 git 历史恢复后归档（来源仓工作树不再保留）。

最新一份产物仍留在各自工作仓：E7 `daily/20261227.json`；E6 `daily/20261227.json` +
`intraday/snapshots/20261228T0200Z.json`；E4 `daily/2026-12-25.json`（及 `.json.gz`）。
