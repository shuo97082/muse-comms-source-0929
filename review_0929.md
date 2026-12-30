# review_0929
ZIP muse-comms-20261230-1652.zip 553837字节 102条目 SHA256 db93261db3fec8f236e52f3741844799243219ee14f0f82d06fe5906aff41530
Linux 433 collected 432 passed 0 failed 0 error 1 skipped(Windows msvcrt锁) compileall通过
Windows Actions待父代理复跑(build跳过)。只取消过度动画，未验证真实Windows字幕渲染和内存下降。
修改: src/subtitle_overlay.py src/main.py src/version.py tests/test_stage21.py packaging/installer.iss packaging/version_info.txt README.md CHANGELOG.md docs/RELEASE-CHECKLIST.md

```diff
diff -ru '--exclude=__pycache__' 0.9.28/CHANGELOG.md 0.9.29/CHANGELOG.md
--- 0.9.28/CHANGELOG.md	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/CHANGELOG.md	2026-12-30 08:52:16.998511917 +0000
@@ -1,5 +1,18 @@
 # 更新日志
 
+## 0.9.29（2026-12-30，界面动画优化候选版）
+
+- 字幕窗取消文字淡入：原文/“翻译中…”/译文立即更新，
+  清残留旧动画与 graphics effect；过期自动隐藏（500ms
+  刷新）、位置恢复、置顶、拖动不变，无 fade_out。
+- 字幕预览取消淡入，数字标签取消 roll_number 滚动，
+  滑杆 setText 实时更新不启动 QTimer。
+- 保留按钮 press_bounce 与运行状态小圆点 pulse，
+  anim.py 函数保留。未改音频/ASR/翻译/Azure/VAD/安全边界。
+- Linux 433 collected、432 passed、0 failed、0 error、
+  1 skipped（Windows msvcrt 锁）。真实 Windows 字幕
+  渲染与内存下降未验证。
+
 ## 0.9.28（2026-12-30，最后一轮源码收尾）
 
 - warmup 启动守卫补齐，线程全退出后释放 ASR 模型引用。
diff -ru '--exclude=__pycache__' 0.9.28/README.md 0.9.29/README.md
--- 0.9.28/README.md	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/README.md	2026-12-30 08:52:16.998739468 +0000
@@ -63,7 +63,7 @@
 python -m unittest discover tests -v
 ```
 
-测试计数（2026-12-30 云端 Linux 独立运行，0.9.28）：432 collected、431 passed、0 failed、0 error、1 skipped。跳过的 1 项为 Windows msvcrt 文件锁测试（非 Windows 环境跳过）。GitHub Actions Windows 复跑与实机验证见 docs/LOW-MEMORY-0.9.26.md 与发布清单，未验证项不冒充通过。
+测试计数（2026-12-30 云端 Linux 独立运行，0.9.29）：433 collected、432 passed、0 failed、0 error、1 skipped。跳过的 1 项为 Windows msvcrt 文件锁测试（非 Windows 环境跳过）。GitHub Actions Windows 复跑与实机验证见 docs/LOW-MEMORY-0.9.26.md 与发布清单，未验证项不冒充通过。
 
 ## Azure Translator F0 免费档配置（在线翻译）
 
diff -ru '--exclude=__pycache__' 0.9.28/docs/RELEASE-CHECKLIST.md 0.9.29/docs/RELEASE-CHECKLIST.md
--- 0.9.28/docs/RELEASE-CHECKLIST.md	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/docs/RELEASE-CHECKLIST.md	2026-12-30 08:52:16.998840850 +0000
@@ -1,8 +1,10 @@
 # 发布检查清单
 
-## 最新状态（2026-12-30，0.9.28）
-- 最新源码包为 0.9.28 带时间戳 ZIP（历史原包均保留不覆盖）；
-  432 collected、431 passed、0 failed、
+## 最新状态（2026-12-30，0.9.29）
+- 最新源码包为 0.9.29 带时间戳 ZIP（历史原包均保留不覆盖）；
+  本轮只取消字幕/预览淡入与数字滚动动画，保留
+  press_bounce/pulse；真实 Windows 字幕渲染与内存
+  下降未验证。433 collected、432 passed、0 failed、
   0 error、1 skipped
   （Windows msvcrt 锁，Linux 跳过），compileall 通过，解压
   独立复跑一致，包内无密钥/个人配置/日志/模型/archive。
diff -ru '--exclude=__pycache__' 0.9.28/packaging/installer.iss 0.9.29/packaging/installer.iss
--- 0.9.28/packaging/installer.iss	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/packaging/installer.iss	2026-12-30 08:51:41.383270920 +0000
@@ -1,7 +1,7 @@
 ; Muse Comms Inno Setup 安装包脚本模板（Windows 上编译，未在云端验证）
 ; 前置：先跑 build_windows.bat 生成 dist\MuseComms\，再用 Inno Setup 6 打开本文件编译。
 #define MyAppName "Muse Comms"
-#define MyAppVersion "0.9.28"  ; 与 src/version.py 保持一致
+#define MyAppVersion "0.9.29"  ; 与 src/version.py 保持一致
 #define MyAppExeName "MuseComms.exe"
 
 [Setup]
diff -ru '--exclude=__pycache__' 0.9.28/packaging/version_info.txt 0.9.29/packaging/version_info.txt
--- 0.9.28/packaging/version_info.txt	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/packaging/version_info.txt	2026-12-30 08:51:41.383338621 +0000
@@ -4,8 +4,8 @@
 # 强制校验，构建脚本打包前先跑测试，版本漂移会被拦截。
 VSVersionInfo(
   ffi=FixedFileInfo(
-    filevers=(0, 9, 28, 0),
-    prodvers=(0, 9, 28, 0),
+    filevers=(0, 9, 29, 0),
+    prodvers=(0, 9, 29, 0),
     mask=0x3f,
     flags=0x0,
     OS=0x40004,
@@ -20,12 +20,12 @@
         '080404b0',
         [StringStruct('CompanyName', 'Muse Comms'),
         StringStruct('FileDescription', 'Muse Comms 实时游戏语音翻译'),
-        StringStruct('FileVersion', '0.9.28'),
+        StringStruct('FileVersion', '0.9.29'),
         StringStruct('InternalName', 'MuseComms'),
         StringStruct('LegalCopyright', 'Muse Comms'),
         StringStruct('OriginalFilename', 'MuseComms.exe'),
         StringStruct('ProductName', 'Muse Comms'),
-        StringStruct('ProductVersion', '0.9.28')])
+        StringStruct('ProductVersion', '0.9.29')])
       ]),
     VarFileInfo([VarStruct('Translation', [0x0804, 1200])])
   ]
diff -ru '--exclude=__pycache__' 0.9.28/src/main.py 0.9.29/src/main.py
--- 0.9.28/src/main.py	2026-12-30 07:18:20.000000000 +0000
+++ 0.9.29/src/main.py	2026-12-30 08:51:41.383119533 +0000
@@ -27,7 +27,7 @@
                                QPushButton, QSlider, QSpinBox, QVBoxLayout,
                                QWidget)
 
-from anim import PULSE_INTERVAL_MS, fade_in, press_bounce, pulse_alpha, roll_number
+from anim import PULSE_INTERVAL_MS, press_bounce, pulse_alpha
 from audio_capture import (UnifiedCapture, diagnose,
                            list_output_devices, loopback_available,
                            pick_device)
@@ -329,8 +329,7 @@
             f"{int(s.get('opacity', 0.85) * 100)}%")
         row.addWidget(self.opacity_label)
         self.opacity_slider.valueChanged.connect(
-            lambda v: (roll_number(self.opacity_label, v, "{}%"),
-                       self._refresh_subtitle_preview()))
+            self._apply_opacity_preview)
         row.addWidget(QLabel("位置 X"))
         self.x_spin = QSpinBox(value=s.get("x", 100), minimum=-7680,
                                maximum=7680)  # 负坐标=副屏在主屏左侧
@@ -369,10 +368,7 @@
         reset_azure_btn.clicked.connect(self.reset_azure_quota)
         row.addWidget(reset_azure_btn)
         preview_btn = QPushButton("预览字幕")
-        preview_btn.clicked.connect(
-            lambda: (fade_in(self.subtitle_preview),
-                     self._on_subtitle("Two on A site, one low.",
-                                       "A点两个人，一个残血。")))
+        preview_btn.clicked.connect(self._preview_subtitle)
         row.addWidget(preview_btn)
         bl.addLayout(row)
         row = QHBoxLayout()
@@ -461,6 +457,17 @@
                 f"设备状态：检测到 {len(self._devices)} 个输出设备，"
                 f"当前选择 {self.device_combo.currentText()}")
 
+    def _apply_opacity_preview(self, value):
+        """透明度滑杆实时更新数值与预览，不启动滚动动画 timer。"""
+        self.opacity_label.setText(f"{int(value)}%")
+        self._refresh_subtitle_preview()
+
+    def _preview_subtitle(self):
+        """预览字幕直接显示，不淡入。"""
+        self.subtitle_preview.show()
+        self._on_subtitle("Two on A site, one low.",
+                          "A点两个人，一个残血。")
+
     def _refresh_subtitle_preview(self):
         """字幕预览实时跟随大小/文字色/背景色/不透明度。"""
         if not hasattr(self, "subtitle_preview"):
@@ -472,7 +479,7 @@
 
     def _apply_ui_font_size(self, value):
         """界面字体大小实时生效（应用并保存时持久化）。"""
-        roll_number(self.ui_font_label, value, "{}px")
+        self.ui_font_label.setText(f"{int(value)}px")
         app = QApplication.instance()
         if app is not None:
             app.setStyleSheet(build_stylesheet(value))
diff -ru '--exclude=__pycache__' 0.9.28/src/subtitle_overlay.py 0.9.29/src/subtitle_overlay.py
--- 0.9.28/src/subtitle_overlay.py	2026-12-30 03:49:20.000000000 +0000
+++ 0.9.29/src/subtitle_overlay.py	2026-12-30 08:51:41.381814778 +0000
@@ -9,7 +9,6 @@
 from PySide6.QtGui import QFont, QGuiApplication
 from PySide6.QtWidgets import QLabel, QVBoxLayout, QWidget
 
-from anim import fade_in
 from subtitle_geometry import default_position, ensure_visible
 from subtitle_queue import SubtitleQueue
 from subtitle_skins import format_original, subtitle_style
@@ -351,7 +350,13 @@
             text = self._labels[i].text()
             if self._label_texts[i] != text:
                 self._label_texts[i] = text
-                fade_in(self._labels[i])  # 新字幕行淡入，不闪烁旧行
+                # 字幕文字立即更新，不淡入/淡出；清掉可能残留的旧动画
+                old = getattr(self._labels[i], "_anim_fade", None)
+                if old is not None:
+                    old.stop()
+                    self._labels[i]._anim_fade = None
+                self._labels[i].setGraphicsEffect(None)
+                self._labels[i].show()
         for label in self._labels[idx:]:
             label.hide()
         for i in range(idx, len(self._label_texts)):
diff -ru '--exclude=__pycache__' 0.9.28/src/version.py 0.9.29/src/version.py
--- 0.9.28/src/version.py	2026-12-30 08:26:10.000000000 +0000
+++ 0.9.29/src/version.py	2026-12-30 08:51:41.383205862 +0000
@@ -1,3 +1,3 @@
 """版本号单一事实源：界面标题、打包、更新日志共用。"""
-__version__ = "0.9.28"
+__version__ = "0.9.29"
 VERSION = __version__
diff -ru '--exclude=__pycache__' 0.9.28/tests/test_stage21.py 0.9.29/tests/test_stage21.py
--- 0.9.28/tests/test_stage21.py	2026-12-29 05:18:10.000000000 +0000
+++ 0.9.29/tests/test_stage21.py	2026-12-30 08:51:49.618305738 +0000
@@ -62,17 +62,67 @@
         self.assertGreaterEqual(PULSE_INTERVAL_MS, 100)
 
 
+def _method_src(src, name):
+    """按 AST 取类方法源码段，用于断言方法体内无动画调用。"""
+    import ast
+    tree = ast.parse(src)
+    for node in ast.walk(tree):
+        if isinstance(node, ast.FunctionDef) and node.name == name:
+            return ast.get_source_segment(src, node)
+    raise AssertionError(f"method {name} not found")
+
+
 class WiringTest(unittest.TestCase):
-    def test_main_wires_animations(self):
+    def test_main_keeps_bounce_pulse_drops_fade_roll(self):
+        src = _src("main.py")
+        # 保留：按钮 press_bounce、运行状态小圆点 pulse
+        self.assertIn("press_bounce(self.listen_btn)", src)
+        self.assertIn("_pulse_tick", src)
+        # 取消：预览淡入、数字标签滚动（含导入）
+        self.assertNotIn("fade_in(self.subtitle_preview)", src)
+        self.assertNotIn("fade_in", src)
+        self.assertNotIn("roll_number(self.opacity_label", src)
+        self.assertNotIn("roll_number(self.ui_font_label", src)
+        self.assertNotIn("roll_number", src)
+        # 预览走普通方法直接显示
+        self.assertIn("preview_btn.clicked.connect(self._preview_subtitle)",
+                      src)
+        body = _method_src(src, "_preview_subtitle")
+        self.assertIn("self.subtitle_preview.show()", body)
+        self.assertIn('self._on_subtitle("Two on A site, one low."', body)
+        self.assertNotIn("fade_in", body)
+
+    def test_sliders_update_labels_immediately_no_timer(self):
         src = _src("main.py")
-        for token in ("press_bounce(self.listen_btn)", "roll_number(",
-                      "_pulse_tick", "fade_in(self.subtitle_preview)"):
-            self.assertIn(token, src)
+        body = _method_src(src, "_apply_opacity_preview")
+        self.assertIn('self.opacity_label.setText(f"{int(value)}%")', body)
+        self.assertIn("self._refresh_subtitle_preview()", body)
+        self.assertNotIn("QTimer", body)
+        self.assertNotIn("roll_number", body)
+        self.assertIn("self.opacity_slider.valueChanged.connect("
+                      "\n            self._apply_opacity_preview)", src)
+        body = _method_src(src, "_apply_ui_font_size")
+        self.assertIn('self.ui_font_label.setText(f"{int(value)}px")', body)
+        self.assertNotIn("QTimer", body)
+        self.assertNotIn("roll_number", body)
 
-    def test_overlay_fades_new_lines_only(self):
+    def test_overlay_updates_text_immediately_no_fade(self):
         src = _src("subtitle_overlay.py")
-        self.assertIn("fade_in(self._labels[i])", src)
+        self.assertNotIn("fade_in(self._labels[i])", src)
+        self.assertNotIn("fade_in", src)
         self.assertIn("_label_texts", src)
+        # 原文/译文仍正常更新：行循环 setText + 变化时直接显示
+        self.assertIn("label.setText(text)", src)
+        body = _method_src(src, "_refresh")
+        self.assertIn("self._label_texts[i] = text", body)
+        self.assertIn("old.stop()", body)
+        self.assertIn("self._labels[i]._anim_fade = None", body)
+        self.assertIn("self._labels[i].setGraphicsEffect(None)", body)
+        self.assertIn("self._labels[i].show()", body)
+        self.assertNotIn("fade_in", body)
+        self.assertNotIn("fade_out", src)
+        # 过期刷新机制保留（500ms timer 启动点不变）
+        self.assertIn("self._timer.start(500)", src)
 
     def test_glass_subtitle_style(self):
         from subtitle_skins import subtitle_style
```
