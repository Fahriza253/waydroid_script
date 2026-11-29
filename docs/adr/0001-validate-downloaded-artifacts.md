# Validate downloaded artifacts before extract

`tools/helper.download_file` must reject failed HTTP responses and refuse non-ZIP bodies (including HTML error pages) before any installable runs `zipfile` extraction. Magisk and other extras share this path; saving a 404 page as `magisk.apk` produced misleading `BadZipFile` errors on Debian and elsewhere.

We considered Magisk-only checks but chose global validation so every **Pinned artifact** fails with an explicit download error instead of dying deep in `General.extract`.