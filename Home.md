## 开发环境搭建
### 预先准备
### VSCode+OpenOCD+JLink调试
#### 1.打开工程
```bash
git clone https://github.com/odriverobotics/ODrive.git
```
 打开vscode ->`File`->`Open Workspace from File...`,打开 */ODrive_Workspace.code-workspace*.
#### 2.配置tup
+ 修改文件名
```{bash}
mv Firmware/tup.config.default Firmware/tup.config 
```
+ 修改主板型号
```patch
-#CONFIG_BOARD_VERSION=v3.5-24V
+CONFIG_BOARD_VERSION=v3.6-56V
```
更多主板型号参考*/Firmware/Tupfile.lua*中的`boards`变量

#### 3.配置OpenOCD+JLink环境
+ 新增*/Firmware/openocd-jlink-swd.cfg*文件并添加以下内容
```cfg
source [find interface/jlink.cfg]
transport select swd

# adapter speed 4000 # 如果放在这儿无效
source [find target/stm32f4x.cfg]
adapter speed 4000

# # write image and restart target
# proc program () {
# 	init
# 	reset init
# 	halt
# 	flash write_image erase out/test.bin 0x08000000
# 	reset run
# 	shutdown
# }

# # reset target and attach to debug
# proc attach () {
# 	init
# 	reset run
# }
```
+ 修改Makefile，ST-Link配置改为JLink配置
```patch
-  OPENOCD := openocd -f interface/stlink-v2.cfg $(PROGRAMMER_CMD) -f target/stm32f4x.cfg -c init
+#   OPENOCD := openocd -f interface/stlink-v2.cfg $(PROGRAMMER_CMD) -f target/stm32f4x.cfg -c init
+  OPENOCD := openocd -f openocd-jlink-swd.cfg -c init

...
-flash-stlink2: all
+flash-jlink: all

...
-flash: flash-stlink2
+flash: flash-jlink

...
-.PHONY: stlink2-config flash-stlink2 gdb-stlink2 erase-stlink2 unlock-stlink2
+.PHONY: stlink2-config flash-jlink gdb-stlink2 erase-stlink2 unlock-stlink2
```

#### 4. 配置VSCode
+ 修改*.vscode/task.json*文件

```patch
-            "label": "flash - ST-Link",
+            "label": "flash - JLink",

```
+ 修改*.vscode/launch.json*文件，以支持JLink调试

```patch
-            "name": "Debug ODrive v3.x - ST-Link",
+            "name": "Debug ODrive v3.x - JLink",
             "executable": "${workspaceRoot}/build/ODriveFirmware.elf",
             "configFiles": [
-                "interface/stlink-v2.cfg",
-                "target/stm32f4x_stlink.cfg",
+                "openocd-jlink-swd.cfg",

...

-            "name": "Debug ODrive v3.x - ST-Link - FreeRTOS",
+            "name": "Debug ODrive v3.x - JLink - FreeRTOS",

...

-                "interface/stlink-v2.cfg",
-                "target/stm32f4x_stlink.cfg",
+                "openocd-jlink-swd.cfg",

...

-                "interface/stlink-v2.cfg",
-                "target/stm32f4x_stlink.cfg",
+                "openocd-jlink-swd.cfg",

```




