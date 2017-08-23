# UI name

UI name in `self.uiList` dictionary are in this format `categoryName_functionName_index_actionName_typeExt`, example like
  * process_btn
  * main_left_layout, main_right_layout
  * file_exportConfig_atn, file_importConfig_atn
  * user_itemName_input, user_itemName_input_set_btn
  * main_1_cmdBox, main_2_cmdBox
  * assist_memory_a_clear_btn, assist_memory_b_clear_btn, assist_file_a_load_btn, assist_file_b_load_btn

# Function name

**Function can be categorized by user involvement**
  * direct and indirect user UI responding function, 
    * direct: QAction, QPushButton, hotkey,
    * indirect: itemClicked, itemDoubleClicked, textChanged, activated
  * non-access process function called by function only, like customContextMenuRequested

**Function also can be categorized by automated connection capability**
  * function ends with '_action' can be automatically clicked by QAction or QButton ending with 'atn' and 'btn'
  * function ends with a suffix like '_call', '_process'
  * function has no ending pattern and not supposed to be call by a user UI side, like `self.qui()`, `self.quickMsgAsk()`

**Function also can be categorized by the access level in tool**
  * template core level function are normally named as this format: `categoryAction()`, like 'exportLang()'
  * user class level function are normally named as this format: `categoryName_index_actionName_subPattern()`

# Comment Style

  * enclosure of package #*40
```python
########################################
# ----  CORE TEMPLATE FUNCTIONS ----   #
#     note: dont touch code below      #
########################################
```
  * core level section separation, #*45 
```python
#############################################
# window instance creation
#############################################
```
  * function level group separation, 40 = #+=*39, 31 = #-*30
```python
#=======================================
# file process functions
#=======================================

#------------------------------
# overwrite functions
#------------------------------

```
  * function level step separation
```python
# ---- file pre-process function ----
```
  * code level block separation
```python
# ---- data check
# -- name validation
# - string type: conversion
# ---- data package
# ---- data output

# 1. machine part
# 1.1 machine creation
# 1.2 machine package
# 2. people part
# 3. finish
```

  * UI code separation
```python
# level 1: main tab
# level 2: main tab -> tab grps
# level 3: main tab -> tab grps -> elements: user tab
# level 3: main tab -> tab grps -> elements: machine tab
# level 3: main tab -> tab grps -> elements: disk tab
```