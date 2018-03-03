
# Example Code

## Hotkey Listing in self.hotkey
```python
def hotkey_action(self):
    txt_list = []
    for each_key in self.hotkey.keys():
        txt_list.append(each_key+' : '+unicode(self.hotkey[each_key].key().toString()))
    self.quickMsg('\n'.join(txt_list))
```

## UI design tricks

* invisible but function button 
```python
self.uiList['secret_btn'] = QtWidgets.QPushButton(self) 
self.uiList['secret_btn'].setText("")
self.uiList['secret_btn'].setGeometry(0, 0, 50, 20)
self.uiList['secret_btn'].setStyleSheet("QPushButton{background-color: rgba(0, 0, 0,0);} QPushButton:pressed{background-color: rgba(0, 0, 0,0); border: 0px;} QPushButton:hover{background-color: rgba(0, 0, 0,0); border: 0px;}")
#:hover:pressed:focus:hover:disabled
```

## UI interaction tricks

* drag and drop and event on widget
```python
# add drag and drop event for a QLineEdit, so it accept file path to set its text
self.uiList['proj_filePath_input'].installEventFilter(self) # let main windows handle its event
 
# the main window event filter function
def eventFilter(self, object, event):
    if event.type() == QtCore.QEvent.DragEnter:
        data = event.mimeData()
        urls = data.urls()
        if object is self.uiList['proj_filePath_input'] and (urls and urls[0].scheme() == 'file'):
            event.acceptProposedAction()
        return 1
    elif event.type() == QtCore.QEvent.Drop:
        data = event.mimeData()
        urls = data.urls()
        if object is self.uiList['proj_filePath_input'] and (urls and urls[0].scheme() == 'file'):
            filePath = unicode(urls[0].path())[1:]
            print(filePath)
            object.setText(filePath)
        return 1
    return 0
```

## Window tricks

* convert QMainWindow instance into QWidget to be able into embed into other widget 
```python
new_CustomMainWindowClass.setWindowFlags(QtCore.Qt.Widget)
new_CustomMainWindowClass.menuBar().hide()
new_CustomMainWindowClass.statusBar().hide()
```
* always on top window
```python
# While in Maya, don't set Maya as its parent if you use this flag
self.setWindowFlags(QtCore.Qt.WindowStaysOnTopHint) 
```
* always on top with menu item 
```python
if hostMode == 'desktop':
    self.quickMenuAction('toggleTopFlag_atn','Toggle Always Top &T','Toggle Always Top.','', cur_menu)
    self.uiList['toggleTopFlag_atn'].setShortcut(QtGui.QKeySequence("Ctrl+T"))
    self.uiList['toggleTopFlag_atn'].setCheckable(1)
    self.uiList['toggleTopFlag_atn'].setChecked(0)
 
def toggleTopFlag_action(self):
    if self.uiList['toggleTopFlag_atn'].isChecked():
        self.setWindowFlags(self.windowFlags() | QtCore.Qt.WindowStaysOnTopHint)
        self.show()
    else:
        self.setWindowFlags(self.windowFlags() & ~QtCore.Qt.WindowStaysOnTopHint)
        self.show()
```
* hide window border frame
```python
# While in Maya, use QDialog instead, as QMainWindow with this flag will make window disappear
self.setWindowFlags(QtCore.Qt.FramelessWindowHint)
```
* combine above 2, best solution for frameless dialog inside Maya 
```python
# while in Maya, don't set Maya as its parent if you use this flag
self.setWindowFlags(QtCore.Qt.FramelessWindowHint | QtCore.Qt.WindowStaysOnTopHint)
```
* transparent and non-regular shape window 
```python
# note: use alpha png as irregular shape window
# note: use black color as background color, as it creates better look than white for semi-transparent edge, like pre-mutiply
self.setAttribute(QtCore.Qt.WA_TranslucentBackground)
self.setStyleSheet("background-color: rgba(0, 0, 0,0);")
```
## Window Interaction Functions
* window right click menu 
```python
def contextMenuEvent(self, event):
    menu = QtWidgets.QMenu(self)
    quitAction = menu.addAction("Quit")
    action = menu.exec_(self.mapToGlobal(event.pos()))
    if action == quitAction:
        self.close()
```
* window drag and move
```python
self.drag_position=QtGui.QCursor.pos() # need init it first after creation
 
def mouseMoveEvent(self, event):
    if (event.button() == QtCore.Qt.LeftButton):
        self.move(event.globalPos().x() - self.drag_position.x(),
            event.globalPos().y() - self.drag_position.y())
    event.accept()
def mousePressEvent(self, event):
    if (event.button() == QtCore.Qt.LeftButton):
        self.drag_position = event.globalPos() - self.pos()
    event.accept()
```
## UI Response functions

* Maya _input_set_btn auto-response with set selection into input
```python
# maya related custom default button input function
def default_action(self, ui_name):
    if ui_name.endswith('_input_set_btn'):
        input_ui = ui_name.replace('_input_set_btn', '_input')
        selected = cmds.ls(sl=1)
        if len(selected)>0 and input_ui in self.uiList.keys():
            self.uiList[input_ui].setText(selected[0])
    else:
        print("No action defined for this button: "+ui_name)
```

## UI Data validation
* Maya related data validation
```python
def valid_input_newObj(self, input_name, name_format, msg=None):
    name = self.valid_input_str(input_name, msg=msg)
    if name == None:
        return None
    elif cmds.objExists(name_format.format(name)):
        print("{0} object already exists in the scene".format(name_format.format(name)))
        return None
    return name
def valid_input_obj(self, input_name, msg=None):
    obj = str(self.uiList[input_name].text())
    if not cmds.objExists(obj):
        print("Please define the existing object. {0}".format(msg))
        return None
    return obj
```

## UI file import export
```python
self.qui('filePath_input | fileLoad_btn;Load | fileExport_btn;Export', 'fileBtn_layout;hbox')
 
def fileExport_action(self):
    filePath_input = self.uiList['filePath_input']
    file = unicode(filePath_input.text())
    if file == "":
        file= self.quickFileAsk('export')
    if file == "":
        return
    # update ui
    filePath_input.setText(file)
    # export process
    ui_data = 'Your Data here'
    # file process
    if file.endswith('.dat'):
        self.writeFileData(ui_data, file, binary=1)
    else:
        self.writeFileData(ui_data, file)
    self.quickInfo("File: '"+file+"' creation finished.")
 
def fileLoad_action(self):
    filePath_input = self.uiList['filePath_input']
    file=unicode(filePath_input.text())
    if file == "":
        file= self.quickFileAsk('import')
    if file == "":
        return
    # update ui
    filePath_input.setText(file)
    # import process
    ui_data = ""
    if file.endswith('.dat'):
        ui_data = self.readFileData(file, binary=1)
    else:
        ui_data = self.readFileData(file)
    # your data process here
    self.quickInfo("File: '"+file+"' loading finished.")
```
## QTabWidget Interaction

### shortcut for tab switch
```python
def Establish_Connections(self):
    self.hotkey = {}
    for i in range( self.uiList['main_tab'].count() ):
        self.hotkey['tab_{}'.format(i)] = QtWidgets.QShortcut(QtGui.QKeySequence( "Ctrl+{}".format(i+1) ), self)
        self.hotkey['tab_{}'.format(i)].activated.connect(partial(self.showTab, i))
        
def showTab(self, index):
    self.uiList['main_tab'].setCurrentIndex(index)
```

## QTreeWidget Interaction

### Search Tree and Filter Clear (Example)

```python
# new template built-in function filter_tree() since template v010
self.uiList['result_tree_search_input'].textChanged.connect(partial(self.filter_tree, 'result_tree'))

def any_tree_update_function(self):
    # whatever you do
    # after update
    self.cache_tree('result_tree', force=1)
```

```python
# old breakdown method, use above new method
def Establish_Connections(self):
    # ....
    self.uiList['node_tree_search_input'].textChanged.connect(self.tree_search_action)
    # ....
    self.hotkey = {}
    self.hotkey['tree_search_clear'] = QtWidgets.QShortcut(QtGui.QKeySequence( "Ctrl+D"), self)
    self.hotkey['tree_search_clear'].activated.connect(self.tree_search_clear_action)
    # ....
def tree_update_action(self):
    cur_tree_name = 'node_tree'
    cur_tree = self.uiList[cur_tree_name]
    # updating data in tree
    # .....
    # end of updating
    # cache tree data for search
    if 'cache' not in self.memoData:
        self.memoData['cache'] = {}
    self.memoData['cache'][cur_tree_name] = self.TreeToData(cur_tree, cur_tree.invisibleRootItem())
    print('col count: {0}'.format(cur_tree.columnCount()))
                
def tree_search_action(self):
    cur_tree_name = 'node_tree'
    cur_tree = self.uiList[cur_tree_name]
    word = unicode(self.uiList[cur_tree_name+'_search_input'].text())
    # make sure cache is done before search
    if 'cache' not in self.memoData:
        self.memoData['cache'] = {}
    if cur_tree_name not in self.memoData['cache']:
        self.memoData['cache'][cur_tree_name] = self.TreeToData(cur_tree, cur_tree.invisibleRootItem())
        print('col count: {0}'.format(cur_tree.columnCount()))
    # filter and show
    # -- reset back to cache
    parentNode = cur_tree.invisibleRootItem()
    if word != '':
        cur_tree.clear()
        self.DataToTree(cur_tree, parentNode, self.memoData['cache'][cur_tree_name], filter=word)
    else:
        cur_tree.clear()
        self.DataToTree(cur_tree, parentNode, self.memoData['cache'][cur_tree_name])

def tree_search_clear_action(self):
    cur_tree_name = 'node_tree'
    self.uiList[cur_tree_name+'_search_input'].setText('')
```

### Per Tree Right-Click Menu (Example)
```python
def setupUI(self):
    # ....
    cur_tree_name = 'dev_tree'
    cur_tree = self.uiList[cur_tree_name]
    cur_tree.setContextMenuPolicy(QtCore.Qt.CustomContextMenu)
    
    self.uiList[cur_tree_name+'_menu'] = QtWidgets.QMenu()
    cur_menu = self.uiList[cur_tree_name+'_menu']
    self.uiList['dev_tree_openSync_atn'] = QtWidgets.QAction('Open Sync Folder', self)
    cur_menu.addAction(self.uiList['dev_tree_openSync_atn'])
    self.uiList['dev_tree_createFolder_atn'] = QtWidgets.QAction('Create Folder', self)
    cur_menu.addAction(self.uiList['dev_tree_createFolder_atn'])
    # ....

def Establish_Connections(self):
    # ....
    self.uiList['dev_tree'].customContextMenuRequested.connect(self.dev_tree_menu_call)
    # ....

def dev_tree_menu_call(self, point):
    self.uiList['dev_tree_menu'].exec_(self.uiList['dev_tree'].mapToGlobal(point))

# menu action definitions
def dev_tree_openSync_action(self):
    pass
def dev_tree_createFolder_action(self):
    pass
```