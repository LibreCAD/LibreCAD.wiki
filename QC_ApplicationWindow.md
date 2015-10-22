## Facts
- subclass of QMainWindow
- initializes widgets
- slots for non-drawing actions

## Object Tree
This was produced in debug mode using `dumpObjectTree`.
Commit: https://github.com/LibreCAD/LibreCAD/commit/58afc32ac8a3da5f3f3c79af541d15f79fdeb9e5
```
QC_ApplicationWindow:: 
    QDockWidget::BlockDW 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QG_BlockWidget::Block 
            QTableView:: 
                QWidget::qt_scrollarea_viewport 
                QWidget::qt_scrollarea_vcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QStyledItemDelegate:: 
                QHeaderView:: 
                    QWidget::qt_scrollarea_viewport 
                    QWidget::qt_scrollarea_hcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QWidget::qt_scrollarea_vcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QItemSelectionModel:: 
                QHeaderView:: 
                    QWidget::qt_scrollarea_viewport 
                    QWidget::qt_scrollarea_hcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QWidget::qt_scrollarea_vcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QItemSelectionModel:: 
                QTableCornerButton:: 
                QItemSelectionModel:: 
                QWidget::qt_scrollarea_hcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
            QVBoxLayout:: 
                QHBoxLayout:: 
                QHBoxLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QMainWindowLayout::_layout 
    QRubberBand::qt_rubberband 
    QG_ActionHandler:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
    QDockWidget::LayerDW 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QG_LayerWidget::Layer 
            QAbstractTableModel:: 
            QTableView:: 
                QWidget::qt_scrollarea_viewport 
                QWidget::qt_scrollarea_vcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QStyledItemDelegate:: 
                QHeaderView:: 
                    QWidget::qt_scrollarea_viewport 
                    QWidget::qt_scrollarea_hcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QWidget::qt_scrollarea_vcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QItemSelectionModel:: 
                QHeaderView:: 
                    QWidget::qt_scrollarea_viewport 
                    QWidget::qt_scrollarea_hcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QWidget::qt_scrollarea_vcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QItemSelectionModel:: 
                QTableCornerButton:: 
                QItemSelectionModel:: 
                QWidget::qt_scrollarea_hcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
            QVBoxLayout:: 
                QHBoxLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QLineEdit:: 
                QWidgetLineControl:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QDockWidget::LibraryDW 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QG_LibraryWidget::Library 
            QVBoxLayout:: 
            QTreeView:: 
                QWidget::qt_scrollarea_viewport 
                QStyledItemDelegate:: 
                QHeaderView:: 
                    QWidget::qt_scrollarea_viewport 
                    QWidget::qt_scrollarea_hcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QWidget::qt_scrollarea_vcontainer 
                        QScrollBar:: 
                        QBoxLayout:: 
                    QItemSelectionModel:: 
                QItemSelectionModel:: 
                QWidget::qt_scrollarea_hcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QWidget::qt_scrollarea_vcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
            QListView:: 
                QWidget::qt_scrollarea_viewport 
                QWidget::qt_scrollarea_hcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QWidget::qt_scrollarea_vcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QStyledItemDelegate:: 
                QItemSelectionModel:: 
            QPushButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QDockWidget::CommandDW 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QG_CommandWidget::Command 
            QVBoxLayout::vboxLayout 
                QHBoxLayout::hboxLayout 
            QG_CommandHistory::teHistory 
                QWidget::qt_scrollarea_viewport 
                QWidget::qt_scrollarea_hcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QWidget::qt_scrollarea_vcontainer 
                    QScrollBar:: 
                    QBoxLayout:: 
                QWidgetTextControl:: 
                    QTextDocument:: 
                        QTextDocumentLayout:: 
                            QTextImageHandler:: 
                        QTextFrame:: 
                QAction:: 
                QAction:: 
                QAction:: 
            QLabel::lCommand 
            QFrame::line1 
            QG_CommandEdit::leCommand 
                QWidgetLineControl:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QActionGroup:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
        QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QMenuBar:: 
        QToolButton::qt_menubar_ext_button 
        QMenu::File 
            QAction:: 
            QMenu::Import 
                QAction:: 
            QMenu::Export 
                QAction:: 
            QAction:: 
            QAction:: 
            QAction:: 
        QMenu::settings_menu 
            QAction:: 
        QMenu::Edit 
            QAction:: 
            QAction:: 
            QAction:: 
        QMenu::order_menu 
            QAction:: 
        QMenu::view_menu 
            QAction:: 
            QAction:: 
        QMenu::Select 
            QAction:: 
        QMenu::Draw 
            QAction:: 
            QMenu::Line 
                QAction:: 
            QMenu::Circle 
                QAction:: 
            QMenu::Curve 
                QAction:: 
            QMenu::Ellipse 
                QAction:: 
            QMenu::Polyline 
                QAction:: 
        QMenu::misc_menu 
            QAction:: 
        QMenu::dimension_menu 
            QAction:: 
        QMenu::Modify 
            QAction:: 
        QMenu::snap_menu 
            QAction:: 
        QMenu::Info 
            QAction:: 
        QMenu::layer_menu 
            QAction:: 
        QMenu::block_menu 
            QAction:: 
        QMenu::Window 
            QAction:: 
        QMenu::Help 
            QAction:: 
            QAction:: 
        QMenu::Dockwidgets 
            QAction:: 
        QMenu::toolbars_menu 
            QAction:: 
        QMenu:: 
            QAction:: 
        QMdi::ControlLabel:: 
        QMdi::ControllerWidget:: 
    QToolBar::categories_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
        QWidgetAction:: 
        QToolButton:: 
    QToolBar::file_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::settings_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::edit_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    QToolBar::order_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    QToolBar::view_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_select 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::line_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    QToolBar::circle_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    QToolBar::curve_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_curve 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::ellipse_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_ellipse 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
    QToolBar::polyline_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_polyline 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
    QToolBar::misc_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::dimension_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    QToolBar::modify_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_modify 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QG_SnapToolBar::snap_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QAction:: 
        QToolBarSeparator:: 
        QAction:: 
        QToolButton:: 
        QAction:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::info_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
    LC_DockWidget::dock_info 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QG_PenToolBar::pen_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QWidgetAction:: 
        QG_ColorBox::colorbox 
            QStandardItemModel:: 
        QWidgetAction:: 
        QG_WidthBox::widthbox 
            QStandardItemModel:: 
        QWidgetAction:: 
        QG_LineTypeBox::lineTypebox 
            QStandardItemModel:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QToolBar::options_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    LC_CustomToolbar::custom_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QAction:: 
        QToolBarSeparator:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QToolBar::dockwidgets_toolbar 
        QToolBarLayout:: 
        QToolBarExtension::qt_toolbar_ext_button 
        QAction:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    LC_DockWidget::dock_line 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    LC_DockWidget::dock_circle 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    LC_DockWidget::dock_dimension 
        QDockWidgetLayout:: 
        QDockWidgetTitleButton::qt_dockwidget_floatbutton 
        QDockWidgetTitleButton::qt_dockwidget_closebutton 
        QAction:: 
        QFrame:: 
            QGridLayout:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
            QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QStatusBar:: 
        QSizeGrip:: 
        QG_CoordinateWidget::coordinates 
            QHBoxLayout::hboxLayout 
                QVBoxLayout::vboxLayout 
                QVBoxLayout::vboxLayout1 
            QLabel::lCoord1 
            QLabel::lCoord1b 
            QFrame::line1 
            QLabel::lCoord2 
            QLabel::lCoord2b 
        QG_MouseWidget::mouse info 
            QGridLayout::gridLayout 
            QLabel::lRightButton 
            QLabel::lLeftButton 
            QLabel::lMousePixmap 
        QG_SelectionWidget::selections 
            QGridLayout::gridLayout 
            QLabel::lLabel 
            QLabel::lLabelLength 
            QLabel::lEntities 
                QWidgetTextControl:: 
                    QTextDocument:: 
                        QTextDocumentLayout:: 
                            QTextImageHandler:: 
                        QTextFrame:: 
            QLabel::lTotalLength 
                QWidgetTextControl:: 
                    QTextDocument:: 
                        QTextDocumentLayout:: 
                            QTextImageHandler:: 
                        QTextFrame:: 
        QHBoxLayout:: 
            QVBoxLayout:: 
                QHBoxLayout:: 
        QG_ActiveLayerName::QG_ActiveLayerName 
            QVBoxLayout::verticalLayout 
            QLabel::lActiveLayer 
            QLabel::lActiveLayerName 
                QWidgetTextControl:: 
                    QTextDocument:: 
                        QTextDocumentLayout:: 
                            QTextImageHandler:: 
                        QTextFrame:: 
        QTimer:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QAction:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
    QTimer::autosave 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
    QTabBar:: 
        QToolButton:: 
        QToolButton:: 
        QPropertyAnimation:: 
    QFrame:: 
        QVBoxLayout:: 
        QMdiArea:: 
            QWidget::qt_scrollarea_hcontainer 
                QScrollBar:: 
                QBoxLayout:: 
            QWidget::qt_scrollarea_vcontainer 
                QScrollBar:: 
                QBoxLayout:: 
            QWidget:: 
                QMdiSubWindow:: 
                    QMenu:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                        QAction:: 
                    QObject:: 
                    QVBoxLayout:: 
                    QC_MDIWindow:: 
                        QMainWindowLayout::_layout 
                        QRubberBand::qt_rubberband 
                        QG_GraphicView::graphicview 
                            RS_EventHandler:: 
                            RS_Grid:: 
                            QG_ScrollBar:: 
                            QG_ScrollBar:: 
                            QGridLayout:: 
                            QLabel:: 
                            QPropertyAnimation:: 
        QPropertyAnimation:: 
        QPropertyAnimation:: 
```

## Object Info
This was produced in debug mode using `dumpObjectInfo`.
Commit: https://github.com/LibreCAD/LibreCAD/commit/58afc32ac8a3da5f3f3c79af541d15f79fdeb9e5
```
OBJECT QC_ApplicationWindow::unnamed
  SIGNALS OUT
        signal: destroyed(QObject*)
        signal: destroyed()
        signal: objectNameChanged(QString)
          <functor or function pointer>
        signal: windowTitleChanged(QString)
        signal: windowIconChanged(QIcon)
        signal: windowIconTextChanged(QString)
        signal: customContextMenuRequested(QPoint)
        signal: iconSizeChanged(QSize)
          --> LC_CustomToolbar::custom_toolbar _q_updateIconSize(QSize)
          --> QToolBar::file_toolbar _q_updateIconSize(QSize)
          --> QToolBar::edit_toolbar _q_updateIconSize(QSize)
          --> QToolBar::view_toolbar _q_updateIconSize(QSize)
          --> QG_PenToolBar::pen_toolbar _q_updateIconSize(QSize)
          --> QToolBar::options_toolbar _q_updateIconSize(QSize)
          --> QToolBar::settings_toolbar _q_updateIconSize(QSize)
          --> QToolBar::order_toolbar _q_updateIconSize(QSize)
          --> QToolBar::categories_toolbar _q_updateIconSize(QSize)
          --> QToolBar::line_toolbar _q_updateIconSize(QSize)
          --> QToolBar::circle_toolbar _q_updateIconSize(QSize)
          --> QToolBar::curve_toolbar _q_updateIconSize(QSize)
          --> QToolBar::ellipse_toolbar _q_updateIconSize(QSize)
          --> QToolBar::polyline_toolbar _q_updateIconSize(QSize)
          --> QToolBar::misc_toolbar _q_updateIconSize(QSize)
          --> QToolBar::dimension_toolbar _q_updateIconSize(QSize)
          --> QToolBar::modify_toolbar _q_updateIconSize(QSize)
          --> QG_SnapToolBar::snap_toolbar _q_updateIconSize(QSize)
          --> QToolBar::info_toolbar _q_updateIconSize(QSize)
          --> QToolBar::dockwidgets_toolbar _q_updateIconSize(QSize)
        signal: toolButtonStyleChanged(Qt::ToolButtonStyle)
          --> LC_CustomToolbar::custom_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::file_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::edit_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::view_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QG_PenToolBar::pen_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::options_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::settings_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::order_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::categories_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::line_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::circle_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::curve_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::ellipse_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::polyline_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::misc_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::dimension_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::modify_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QG_SnapToolBar::snap_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::info_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
          --> QToolBar::dockwidgets_toolbar _q_updateToolButtonStyle(Qt::ToolButtonStyle)
        signal: gridChanged(bool)
          --> QAction::unnamed setChecked(bool)
        signal: draftChanged(bool)
          --> QAction::unnamed setChecked(bool)
        signal: printPreviewChanged(bool)
          --> QAction::unnamed setChecked(bool)
          --> QAction::unnamed setChecked(bool)
        signal: windowsChanged(bool)
          --> QG_LayerWidget::Layer setEnabled(bool)
          --> QG_BlockWidget::Block setEnabled(bool)
          --> QPushButton::unnamed setEnabled(bool)
          --> QG_CommandWidget::Command setEnabled(bool)
          --> QActionGroup::unnamed setEnabled(bool)
          --> QToolBar::edit_toolbar setEnabled(bool)
          --> QToolBar::order_toolbar setEnabled(bool)
          --> QToolBar::view_toolbar setEnabled(bool)
          --> QG_SnapToolBar::snap_toolbar setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
          --> QAction::unnamed setEnabled(bool)
  SIGNALS IN
          <-- QC_MDIWindow::unnamed slotFileClosing()
          <-- QG_GraphicView::graphicview setPreviousZoomEnable(bool)
          <-- QSingleShotTimer::unnamed finishSplashScreen()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QAction::unnamed execPlug()
          <-- QTimer::autosave slotFileAutoSave()
          <-- QMdiArea::unnamed slotWindowActivated(QMdiSubWindow*)
          <-- QAction::unnamed goto_wiki()
          <-- QAction::unnamed slotHelpManual()
          <-- QAction::unnamed slotHelpAbout()
          <-- QMenu::Window slotWindowsMenuAboutToShow()
          <-- QG_PenToolBar::pen_toolbar slotPenChanged(RS_Pen)
          <-- QAction::unnamed slotFocusCommandLine()
          <-- QAction::unnamed slotViewStatusBar(bool)
          <-- QAction::unnamed slotViewDraft(bool)
          <-- QAction::unnamed slotViewGrid(bool)
          <-- QAction::unnamed slot_fullscreen(bool)
          <-- QAction::unnamed slotImportBlock()
          <-- QAction::unnamed slotFileQuit()
          <-- QAction::unnamed slotFilePrintPreview(bool)
          <-- QAction::unnamed slotFilePrintPDF()
          <-- QAction::unnamed slotFilePrint()
          <-- QAction::unnamed slotFileClose()
          <-- QAction::unnamed slotFileExport()
          <-- QAction::unnamed slotFileSaveAs()
          <-- QAction::unnamed slotFileSave()
          <-- QAction::unnamed slotFileOpen()
          <-- QAction::unnamed slotFileNewTemplate()
          <-- QAction::unnamed slotFileNewNew()
          <-- QAction::unnamed slotScriptRun()
          <-- QAction::unnamed slotScriptOpenIDE()
          <-- QAction::unnamed slotOptionsGeneral()
          <-- QActionGroup::unnamed slot_set_action(QAction*)
          <-- QG_CommandEdit::leCommand setFocus()
          <-- QG_LibraryWidget::Library slotFocus()
          <-- QG_BlockWidget::Block slotFocus()
          <-- QG_LayerWidget::Layer slotFocus()
```