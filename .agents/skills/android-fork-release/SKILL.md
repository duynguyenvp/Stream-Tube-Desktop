---
name: android-fork-release
description: >-
  Use this skill whenever the user asks to release a new Android build on the fork
  (duynguyenvp/Stream-Tube-Desktop), check main for updates, audit incoming Android
  changes for safety, merge main into the android-release branch, bump the version,
  and push a release tag to trigger GitHub Actions.
---

# Android Fork Release

Quy trình phát hành bản Android mới từ nhánh `android-release` trên repo fork `duynguyenvp/Stream-Tube-Desktop`.

## Các bước thực hiện

### 1. Kiểm tra thay đổi trên nhánh `main`
- Đảm bảo working tree sạch: `git status --porcelain` (bỏ qua `.codegraph/` nếu untracked).
- Fetch dữ liệu mới nhất: `git fetch origin` (nếu có remote `upstream`, kiểm tra thêm `git log main..upstream/main --oneline` để biết `main` có đang trễ hơn `upstream/main` không và báo lại cho user).
- Xem các commit và file thay đổi từ `android-release` so với `main`:
  - `git log android-release..main --oneline`
  - `git diff --stat android-release..main -- Android/ .github/workflows/android*.yml`
- Nếu không có commit mới trên `main`, báo rõ cho user và hỏi có muốn tiếp tục build/release lại hay dừng.

### 2. Quét mã nguồn kiểm tra an toàn
- Đọc chi tiết `git diff android-release..main` tập trung vào `Android/` và `.github/workflows/android*.yml`.
- Kiểm tra kỹ các điểm rủi ro:
  - URL/domain lạ gọi ra ngoài, rò rỉ cookies/tokens/dữ liệu người dùng.
  - Thay đổi trong `AppUpdater.kt` (`REPO`, `ALLOWED_REPOS`, logic xác thực `SHA-256`).
  - Quyền (permissions) mới hoặc nhạy cảm trong `AndroidManifest.xml`.
  - Dynamic code loading, payload bị obfuscate, reflection hoặc thực thi lệnh shell đáng ngờ.
  - Dependency mới/không rõ nguồn gốc trong `build.gradle.kts` / `libs.versions.toml`.
  - Thay đổi trong workflow CI có nguy cơ làm lộ `ANDROID_KEYSTORE_*` secrets.
- Tóm tắt ngắn gọn kết quả quét an toàn. **Nếu phát hiện dấu hiệu đáng ngờ hoặc rủi ro, DỪNG LẠI và hỏi user trước khi merge.**

### 3. Merge nhánh `main` vào `android-release`
- Chuyển nhánh và merge:
  ```bash
  git checkout android-release
  git merge main --no-ff -m "Merge main into android-release"
  ```
- Xử lý conflict nếu có (đặc biệt ở `AppUpdater.kt`, `build.gradle.kts`, `RELEASE_NOTES.md`).
- **Xác minh bắt buộc**: `Android/StreamTube-Android/app/src/main/java/com/streamtube/app/data/update/AppUpdater.kt` vẫn giữ đúng:
  ```kotlin
  private const val REPO = "duynguyenvp/Stream-Tube-Desktop"
  private val ALLOWED_REPOS = listOf(REPO)
  ```

### 4. Tăng version và đẩy lên GitHub Actions để build & release
- Kiểm tra tag hiện có trên local và remote để tránh trùng:
  - `git tag -l "android-v*"`
  - `git ls-remote --tags origin "android-v*"`
- Mở `Android/StreamTube-Android/app/build.gradle.kts`:
  - Tăng `versionCode` lên 1.
  - Đặt `versionName` mới cao hơn tag `android-v*` mới nhất trên `origin`.
- Cập nhật `Android/RELEASE_NOTES.md` cho phiên bản mới nếu cần.
- Commit, tạo tag khớp với `versionName` và push:
  ```bash
  git add Android/StreamTube-Android/app/build.gradle.kts Android/RELEASE_NOTES.md
  git commit -m "chore(android): release v<versionName>"
  git tag android-v<versionName>
  git push origin android-release
  git push origin android-v<versionName>
  ```
- Push tag `android-v<versionName>` sẽ tự động kích hoạt `.github/workflows/android-release.yml` trên `duynguyenvp/Stream-Tube-Desktop` để kiểm tra tag khớp `versionName`, chạy unit test, build & ký APK, verify bằng `apksigner`, tạo `SHA256SUMS.txt` và publish GitHub Release.
