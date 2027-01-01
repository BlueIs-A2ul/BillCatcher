# 项目规则

## 构建产物命名

- 所有构建产出的软件文件（APK/AAB 等）文件名必须包含版本号，方便辨识版本。
- 统一格式：`BillCatcher_v{versionName}_{buildType}.apk`，例如 `BillCatcher_v1.8.8_release.apk`、`BillCatcher_v1.8.8_debug.apk`。
- 该规则通过 `app/build.gradle.kts` 中的 `androidComponents.onVariants` 自动设置，发布/自动化脚本与 CI 归档文件名也必须保持一致。
