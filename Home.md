# Welcome to the CodeEditor wiki!   

***

# Introduction   
CodeEditor (RoseCodeEditor) is a profession code editor works on Android device with some wonderful abilities.   
As mentioned in README.md, this code editor supports code highlighting, intelligent auto-completion, code block highlighting and other functions.   
It took me about one month to finish the work for basic framework.   
If you like this project, don't forget to **star** this project! I'll appreciate it.   
# Get started   
This project is still developing and it hasn't been deployed to anywhere.   
So I sorry to tell to that you have to add files of this project to your project manually.   
I will pushlish package to jcenter or other places in future.   
Here are the steps to add this project:   
* Step 1:   
Copy files in src/assets/ to your project(If you do not want to use S5droid language,please go on to next step)  
* Step 2:
Copy files in src/res/layout to your project(Except src/res/layout/activity_main.xml)   
Copy files in src/java/ to your project(Except src/com/rose/editor/android/MainActivity.java)    
* Step 3:
Change these files "import com.rose.editor.android.R" to "import yourPackageName.R" :    
  /src/java/com/rose/editor/android/AutoCompletePanel.java   
  /src/java/com/rose/editor/android/TextComposePanel.java   
* Step 4:
Create the editor in your code and add it to somewhere you like.    
```Java
// Create with Context
RoseEditor editor = new RoseEditor(context);
// Set a language. Otherwise, EmptyLanguage will be used.
editor.setEditorLanguage(new JavaLanguage());
// Set text with a CharSequence
editor.setText("public class Main {\n\n\tpublic static void main(String[] args) {\n\t\t\n\t}\n\n}");
```
* Okay!
Now you have finished all the steps! Start to use this editor in your project!   
Note: Xml attributes are not supported at the moment.
# Public APIs
**Do not rely on any non-public method in project.** As developing, these methods will probably be changed or even be removed from the project. And your application **might crash** because of the unsafe usage.   
Here are the public methods frequently used in `RoseEditor`:   
Method | Description
-|-
setEditable(boolean editable) | Set whether text can be edited   
setCanScale(boolean scale) | Allow to scale text size by thumb   
setText(CharSequence text) | Set the editor's text displaying   
setTextSize(float textSize) | Set the editor's text size in sp unit. This value must be > 0   
getColorScheme() | Get the ColorScheme object of this editor   
getText() | Get text. Modification to this result object is not suggested.   
setHighlightCurrentBlock(boolean highlightCurrentBlock) | Set whether current code block will be highlighted (For vertical line)   
setPaintLabel(boolean paintLabel) |  Set whether current code block will be highlighted (For line background)   
setEditorLanguage(EditorLanguage language) | Set a new language for editor. This will probably cause highlight to change.(If null, EmptyLanguage will be used)   
setBlockLineWidth(float width) | Set the width of vertical code block line(Size dip)   
setScrollBarEnabled(boolean enabled) | Whether display vertical scroll bar when scrolling fast   
setDisplayLnPanel(boolean displayLnPanel) | Set whether show a panel to show user central line number when vertical scroll bar is being touched   
setLnTip(String prefix) | Set the tip text before line number for the line number panel   
setAutoIndent(boolean enabled) | Set whether auto indent when user enters a 'newline'   
setTabWidth(int width) | Set tab width.This value will be used on auto indent   
formatCode() | Call the language to format code   
undo() | Undo last action if there is   
redo() | Redo last action if there is   
setUndoEnabled(boolean enabled) | Enable / disabled undo manager.If false,cache in undo manager will immediately be deleted.   
setDrag(boolean drag) | Disable filling   
setDividerMargin(float dividerMargin) | Set margin of divider between line number and text   
setDividerWidth(float dividerWidth) | Set width of divider between line number and text   
setTypefaceLineNumber(Typeface typefaceLineNumber) | Line number's typeface. Default Typeface.MONOSPACE   
setTypefaceText(Typeface typefaceText) | Set text's typeface   
setLineNumberAlign(Paint.Align align) | Set line number align. LEFT,CENTER,RIGHT available.   
setCursorWidth(float width) | Width of cursor   
getLineCount() | Line count of text   
getFirstVisibleLine() | Get first visible line on screen   
getLastVisibleLine() | Get last visible line on screen   
copyText() | Copy text selected to clipboard   
pasteText() | Paste text from clipboard   
moveSelectionDown() | Move selection down
moveSelectionUp() | Move selection up
moveSelectionLeft() | Move selection left
moveSelectionRight() | Move selection right
moveSelectionHome() | Move home
moveSelectionEnd() | Move end
movePageUp() | Move up distance of one page (If available)
movePageDown() | Move down distance of one page (If available)
hideAutoCompletePanel() | Hide the panel immediately
setSelection(int line, int column) | Set cursor position
setSelectionRegion(int lineLeft, int columnLeft, int lineRight, int columnRight) | Set cursor range
selectAll() | Select all text