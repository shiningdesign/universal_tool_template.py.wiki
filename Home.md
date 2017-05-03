====== Template V10 ======

-   to add
    -   openFolder()
    -   treewidget related, load\_dir\_tree based on pattern (Piper, DirLister)
    -   treeToData. dataToTree (GearBox)
    -   config read and override (Dever) ===== Template Features =====
-   **Template version indicator** <code python>tpl\_ver = 10.0</code>
-   **Mode Detection** <code python>hostMode = "": (maya, houdini, nuke, blender, desktop) qtMode = 0 : (0: PySide; 1 : PyQt, 2: PySide2, 3: PyQt5) pyMode = '' : ('2.7', '3.6') osMode = 'other' : ('win', 'mac', 'linux') </code>
-   **module preload** <code python>sys, os, glob, partial, json, cPickle, re, ctypes</code>
-   **template class** <code python>QtWidgets.QMainWindow</code>
-   **initial built-in parameter** <code python> class UniversalToolUI(super\_class): def **init**(self, parent=None, mode=0): </code>
-   **built-in attribute** <code python> self.version = "0.1" self.log = 'no version log in user class' self.help = 'no help guide in user class' self.uiList={} \# for ui obj storage self.memoData = {} \# key based variable data storage

self.location = sys.executable self.location = os.path.realpath(sys.modules\[self.**class**.**module**\].**file**)

self.name = self.**class**.**name** self.iconPath = os.path.join(os.path.dirname(self.location),'icons',self.name+'.png') self.iconPix = QtGui.QPixmap(self.iconPath) self.icon = QtGui.QIcon(self.iconPath) self.fileType='.{0}\_EXT'.format(self.name)

self.qui\_core\_dict = { 'vbox': 'QVBoxLayout','hbox':'QHBoxLayout','grid':'QGridLayout', 'form':'QFormLayout', 'split': 'QSplitter', 'grp':'QGroupBox', 'tab':'QTabWidget', 'btn':'QPushButton', 'btnMsg':'QPushButton', 'label':'QLabel', 'input':'QLineEdit', 'check':'QCheckBox', 'choice':'QComboBox', 'txt': 'QTextEdit', 'list': 'QListWidget', 'tree': 'QTreeWidget', 'table': 'QTableWidget', 'space': 'QSpacerItem', 'menu' : 'QMenu', 'menubar' : 'QMenuBar', } self.qui\_user\_dict = {} </code> - **Style setting** <code python> QtWidgets.QApplication.setStyle(QtWidgets.QStyleFactory.create('Cleanlooks')) self.setStyleSheet("QLineEdit:disabled{background-color: gray;}") </code> - **Menu default** <code python> self.uiList\['help\_menu'\] : (helpHostMode\_atnNone, helpPyMode\_atnNone, helpQtMode\_atnNone, helpTemplate\_atnNone, helpGuide\_atnMsg, helpLog\_atnMsg) message : helpGuide\_msg, helpLog\_msg </code> - **Title default** <code python> self.setWindowTitle(self.name + " - v" + self.version + " - host: " + hostMode) self.setWindowIcon(self.icon) self.drag\_position=QtGui.QCursor.pos() - **Core Functions**<code python> \# short syntax UI generation def qui(self, ui\_list\_string, parent\_ui\_string='', insert\_opt='') \# setup main\_layout for UI def setupUI(self, layout='grid') \# link action, button automatically to function with same prefix def Establish\_Connections(self) \# (overideable) a empty default function for un-connected button and action def default\_action(self, ui\_name) \# default message function for un-connectied \_btnMsg button and \_atnMsg action def default\_message(self, ui\_name) </code> - **QLineEdit input check and get and set functions** <code python> def input\_text(self, input\_name, msg=None) def input\_int(self, input\_name, min=None, max=None, msg=None) input\_float(self, input\_name, min=None, max=None, msg=None) input\_choice(self, ui\_name) output\_text(self, ui\_name, text) </code> - **Data File (json, binary) and Text File read and write function** <code python> readDataFile(self,file,binary=0) \# json, pickle binary writeDataFile(self,data,file,binary=0) \# json, pickle binary readTextFile(self, file) writeTextFile(self, txt, file) </code> - **UI language translation creation, loading, exporting functions** <code python> def loadLang(self) self.memoData\['lang'\]={} self.memoData\['lang'\]\['default'\]={} self.memoData\['lang'\]\['default'\]\[ui\_name\] = 'ui\_text'

    self.uiList['language_menu'] : (langDefault_atnLang, )

    self.memoData['lang'][ langName ] = self.readFileData( filePath )
    self.uiList[langName+'_atnLang']

    self.uiList['langExport_atnLang']

def setLang(self, langName) def exportLang(self) self.writeDataFile( self.memoData\['lang'\]\['default'\], file ) </code> - **Menu generation function** <code python> \# create top menu items, ui\_names can be \['file\_menu', 'setting\_menu'\] or 'file\_menu | setting\_menu' def quickMenu(self, ui\_names) menubar = self.menuBar() menubar.addMenu(self.uiList\[uiName\]) \# create submenu item def quickMenuAction(self, objName, title, tip, icon, menuObj) </code> - **UI generation function** <code python> \# generate layout def quickLayout(self, type, ui\_name="") \# generate UI def quickUI(self, part\_list, parentObject="", insert\_opt="") \# generate splitter holder quickSplitUI(self, name, part\_list, type) return self.uiList\[name\] \# generate tab holder def quickTabUI(self, name, tab\_list, tab\_names) return self.uiList\[name\] \# generate group holder def quickGrpUI(self, ui\_name, ui\_label, ui\_layout) return \[self.uiList\[ui\_name\], ui\_layout\] </code> - **UI property function** <code python> \# 0 = fixed; 1 &gt; min; 2 &lt; max; 3 = prefered; 4 = <expanding>; 5 = expanding&gt; Aggresive; 6=4 ignored size input def quickPolicy(self, ui\_list, w, h) </code> - **Feedback UI function** <code python> def quickInfo(self, info) self.statusBar().showMessage(info) def quickMsg(self, msg) tmpMsg = QtWidgets.QMessageBox() def quickMsgAsk(self, msg, mode=0, choice=\[\]) modeOpt = (QtWidgets.QLineEdit.Normal, QtWidgets.QLineEdit.NoEcho, QtWidgets.QLineEdit.Password, QtWidgets.QLineEdit.PasswordEchoOnEdit) txt, ok = QtWidgets.QInputDialog.getText txt, ok = QtWidgets.QInputDialog.getItem def quickFileAsk(self, type, ext=None) return file def quickFolderAsk(self) </code> - **maya UI and Qt UI conversion** <code python> def mui\_to\_qt(self, mui\_name) def qt\_to\_mui(self, qt\_obj) </code> ===== UserClassUI features =====

-   **optional more input userClass initial parameter** <code python> class UserClassUI(UniversalToolUI): def **init**(self, parent=None, mode=0): UniversalToolUI.**init**(self, parent) </code>
-   \*\*optional more qui() \_subfix definition\*\* <code python> self.qui\_user\_dict = {} \# e.g: 'edit': 'LNTextEdit', </code>
-   **UI initialize steps** <code python> self.setupStyle() if isinstance(self, QtWidgets.QMainWindow): self.setupMenu() self.setupWin() self.setupUI() self.Establish\_Connections() self.loadData() self.loadLang() </code>
-   **user menu + template menu** <code python> def setupMenu(self) self.quickMenu('file\_menu;&File | setting\_menu;&Setting | help\_menu;&Help') super(self.**class**,self).setupMenu() </code>
-   **template + user window setting** <code python> def setupWin(self) super(self.**class**,self).setupWin() self.setGeometry(500, 300, 250, 110) </code>
-   \*\* template + user UI creation\*\* <code python> \# template main\_layout super(self.**class**,self).setupUI('hbox') \# user UI self.qui('box\_btn;Box | sphere\_btn;Sphere', 'main\_layout') \# layout margin setup keep\_margin\_layout = \['main\_layout'\] \# optional UI display setting self.quickInfo('Ready') self.statusBar().hide() </code>
-   \*\* template + user UI function connection\*\* <code python> def Establish\_Connections(self) super(self.**class**,self).Establish\_Connections() \# custom ui response \# shortcut connection self.hotkey = {} </code>
-   \*\* load Data and Config function \*\* <code python> def loadData(self) self.memoData\['config'\] = {} </code>
-   \*\* user UI response function\*\* <code python> def process\_action(self) </code>

===== main Instance feature =====

-   single UI for both maya,nuke and desktop (win)

====== File ======

<code javascript install-v5.0_App.mel> /* name: auto maya shelf installer v5.0 - by ying feature: * Fully auto install by this file name, example "install\_Python\_File\_Name.mel" or "install\_PythonFileName.mel" \* the icon should be named as "Python\_File\_Name.png" or "PythonFileName" accordingly inside "icons" folder \* optionally with version number label on top, example: "install-v8.1\_universal\_tool\_template.mel" \* ctrl+ LMB click to pop "reload" submenu \*/ global proc Tool\_Locator (){} // a catcher empty functon for get cmd path global proc string\[\] Tool\_Location\_v2 (){ string $whatIs=`whatIs Tool_Locator`; // actual main dir path get function string $fullPath=`substring $whatIs 25 999`; string $buffer\[\]; int $numTok=`tokenize $fullPath "/" $buffer`; int *n**u**m**L**e**t**t**e**r**s* = *s**i**z**e*(fullPath); int *n**u**m**L**e**t**t**e**r**s**L**a**s**t**F**o**l**d**e**r* = *s**i**z**e*(buffer\[ $numTok - 1 \]); string $scriptLocation=`substring $fullPath 1 ($numLetters-$numLettersLastFolder)`; // script name string $install\_version\_script\_name\_mel = $buffer\[ $numTok - 1 \]; string $install\_version\_script\_name = `substring $install_version_script_name_mel 1 (size($install_version_script_name_mel)-4)`; string $bufferB\[\]; int $numTokB=`tokenize $install_version_script_name "_" $bufferB`; string $install\_version = $bufferB\[0\]; string $script\_name = `substring $install_version_script_name (size($install_version)+2) (size($install_version_script_name))`; string $bufferC\[\]; int $numTokC=`tokenize $install_version "-" $bufferC`; string $action = $bufferC\[0\]; string $version = "";  if($numTokC == 2) $version = *b**u**f**f**e**r**C*\[1\];*i**f*(*s**t**a**r**t**s**W**i**t**h*(version, "v")) $version = `substring $version 2 (size($version))`;

    return {$scriptLocation,$script_name,$version,$action};

} // - step 1: prepare shelf global string $gShelfTopLevel; string $currentShelf = `tabLayout -query -selectTab $gShelfTopLevel`; setParent $currentShelf; // - step 2: prepare path, name, icon, cmd string $tool\_info\[\] = `Tool_Location_v2`; string *i**c**o**n*=tool\_info\[0\] + "icons/" + $tool\_info\[1\] +".png"; string $cmd ="import sys;myPath='"+$tool\_info\[0\]+"';myPath in sys.path or sys.path.append(myPath);"; $cmd+="import "+$tool\_info\[1\]+";"+$tool\_info\[1\]+".main()"; string $reload\_cmd ="reload("+$tool\_info\[1\]+");"; // - step 3: create shelf btn string $curBtn = `shelfButton -c $cmd -ann $tool_info[1] -l $tool_info[1] -imageOverlayLabel $tool_info[2] -overlayLabelColor 0 0 0 -overlayLabelBackColor 0 0 0 0.0 -image $icon -image1 $icon -sourceType "python"`; string $curPop = `popupMenu -parent $curBtn -button 1 -ctl 1`; // sh, alt, ctl menuItem -p $curPop -l "Reload" -c $reload\_cmd -sourceType "python";

print ("// "+$tool\_info\[1\]+" has been added to current shelf.");

</code>

====== Example Code ======

===== UI tricks =====

-   invisible but function button <code python> self.uiList\['secret\_btn'\] = QtWidgets.QPushButton(self) self.uiList\['secret\_btn'\].setText("") self.uiList\['secret\_btn'\].setGeometry(0, 0, 50, 20) self.uiList\['secret\_btn'\].setStyleSheet("QPushButton{background-color: rgba(0, 0, 0,0);} QPushButton:pressed{background-color: rgba(0, 0, 0,0); border: 0px;} QPushButton:hover{background-color: rgba(0, 0, 0,0); border: 0px;}") \#:hover:pressed:focus:hover:disabled </code>

===== Window tricks =====

-   convert QMainWindow instance into QWidget to be able into embed into other widget <code python> new\_CustomMainWindowClass.setWindowFlags(QtCore.Qt.Widget) new\_CustomMainWindowClass.menuBar().hide() new\_CustomMainWindowClass.statusBar().hide() </code>

-   always on top window<code python> \# While in Maya, don't set Maya as its parent if you use this flag self.setWindowFlags(QtCore.Qt.WindowStaysOnTopHint) </code>
-   always on top with menu item <code python> if hostMode == 'desktop': self.quickMenuAction('toggleTopFlag\_atn','Toggle Always Top &T','Toggle Always Top.','', cur\_menu) self.uiList\['toggleTopFlag\_atn'\].setShortcut(QtGui.QKeySequence("Ctrl+T")) self.uiList\['toggleTopFlag\_atn'\].setCheckable(1) self.uiList\['toggleTopFlag\_atn'\].setChecked(0)

def toggleTopFlag\_action(self): if self.uiList\['toggleTopFlag\_atn'\].isChecked(): self.setWindowFlags(self.windowFlags() | QtCore.Qt.WindowStaysOnTopHint) self.show() else: self.setWindowFlags(self.windowFlags() & ~QtCore.Qt.WindowStaysOnTopHint) self.show() </code> \* hide window border frame<code python> \# While in Maya, use QDialog instead, as QMainWindow with this flag will make window disappear self.setWindowFlags(QtCore.Qt.FramelessWindowHint) </code> \* combine above 2, best solution for frameless dialog inside Maya <code python> \# while in Maya, don't set Maya as its parent if you use this flag self.setWindowFlags(QtCore.Qt.FramelessWindowHint | QtCore.Qt.WindowStaysOnTopHint) </code> \* transparent and non-regular shape window <code python> \# note: use alpha png as irregular shape window \# note: use black color as background color, as it creates better look than white for semi-transparent edge, like pre-mutiply self.setAttribute(QtCore.Qt.WA\_TranslucentBackground) self.setStyleSheet("background-color: rgba(0, 0, 0,0);") </code> ===== Window Interaction Functions =====

-   window right click menu <code python> def contextMenuEvent(self, event): menu = QtWidgets.QMenu(self) quitAction = menu.addAction("Quit") action = menu.exec\_(self.mapToGlobal(event.pos())) if action == quitAction: self.close() </code>
-   window drag and move <code python> self.drag\_position=QtGui.QCursor.pos() \# need init it first after creation

def mouseMoveEvent(self, event): if (event.buttons() == QtCore.Qt.LeftButton): self.move(event.globalPos().x() - self.drag\_position.x(), event.globalPos().y() - self.drag\_position.y()) event.accept() def mousePressEvent(self, event): if (event.button() == QtCore.Qt.LeftButton): self.drag\_position = event.globalPos() - self.pos() event.accept() </code>

===== UI Response functions =====

-   Maya \_input\_set\_btn auto-response with set selection into input <code python> \# maya related custom default button input function def default\_action(self, ui\_name): if ui\_name.endswith('\_input\_set\_btn'): input\_ui = ui\_name.replace('\_input\_set\_btn', '\_input') selected = cmds.ls(sl=1) if len(selected)&gt;0 and input\_ui in self.uiList.keys(): self.uiList\[input\_ui\].setText(selected\[0\]) else: print("No action defined for this button: "+ui\_name)
    </code>

===== UI Data validation =====

-   Maya related data validation <code python> def valid\_input\_newObj(self, input\_name, name\_format, msg=None): name = self.valid\_input\_str(input\_name, msg=msg) if name == None: return None elif cmds.objExists(name\_format.format(name)): print("{0} object already exists in the scene".format(name\_format.format(name))) return None return name def valid\_input\_obj(self, input\_name, msg=None): obj = str(self.uiList\[input\_name\].text()) if not cmds.objExists(obj): print("Please define the existing object. {0}".format(msg)) return None return obj </code>

===== UI file import export =====

<code python> self.qui('filePath\_input | fileLoad\_btn;Load | fileExport\_btn;Export', 'fileBtn\_layout;hbox')

def fileExport\_action(self): filePath\_input = self.uiList\['filePath\_input'\] file = unicode(filePath\_input.text()) if file == "": file= self.quickFileAsk('export') if file == "": return \# update ui filePath\_input.setText(file) \# export process ui\_data = 'Your Data here' \# file process if file.endswith('.dat'): self.writeFileData(ui\_data, file, binary=1) else: self.writeFileData(ui\_data, file) self.quickInfo("File: '"+file+"' creation finished.")

def fileLoad\_action(self): filePath\_input = self.uiList\['filePath\_input'\] file=unicode(filePath\_input.text()) if file == "": file= self.quickFileAsk('import') if file == "": return \# update ui filePath\_input.setText(file) \# import process ui\_data = "" if file.endswith('.dat'): ui\_data = self.readFileData(file, binary=1) else: ui\_data = self.readFileData(file) \# your data process here self.quickInfo("File: '"+file+"' loading finished.")

</code>

====== log ======

-   2017.04.2
    -   wiki synced
-   2017.04.10
    -   install mel v5.0 with reload menu
