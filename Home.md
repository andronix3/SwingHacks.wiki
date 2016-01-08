# Welcome to the SwingHacks!  
SwingHacks adding new Features to Swing components.  

## GComboBox  
The hacking goes through GComboBoxEditor and GComboBoxEditorPanel.  

Already implemented:  
* CardSelector  
* NumberSelector  
* GComboBoxCalendarEditor  

Usage:  
`GComboBox<String> cardSelector = new GComboBox<String>(new CardSelector());`  

## GMenu, GPopupMenu, GSeparator
These components extends functionality of JMenu/JPopupMenu with possibility to group menu items.
Each group will be separeted by GSeparator automaticaly and can be shown or hidden just by click on GSeparator.

## OneClickSlider
JSlider with will jump to clicked Location.

## JRangeSlider
JSlider with two thumbs.

## SnapBoundedRangeModel
SnapBoundedRangeModel will snap to defined values if current value is close anough to one of them.

## AnimatedBoundedRangeModel
AnimatedBoundedRangeModel will not immediately jump to given value, instead it will move to it with defined Speed.

## BCLayout
BCLayout - like BorderLayout but components may be also placed in corners.
Obsolete since JNodeLayout is there!

## GScrollBar, GScrollPane
GScrollPane - is an enhanced JScrollPane with (possibly) modified scroll
behavior (useful for tables) and possibility to add additional buttons below
vertical scroll bar.

## GSplitPane
GSplitPane is like JSplitPane, but not restricted (e.g. more then 2 components allowed).  
GSplitPane is not a component itself, insead it has two static methods:  
`createLightweightSplitPane()` and `createHeawyweightSplitPane()`.

## GTable
GTable will always scroll by cell width/height.












