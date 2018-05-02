**Most recent call last.**

## Ctrl+V (disables clipboard during breakpoint, call stack is inaccurate)
- CFV::OnEditPaste
- CFV::AddAction
- CMainFrame::AddAction
- CPatternAction::Redo
- CPatternEditor.Paste(pClipData, m_iPastePos)

Pasting accesses CFamiTrackerView::m_iPastePos .

## Drag and drop

- CPatternAction::SetDragAndDrop
    - PASTE_DRAG

then

- CFamiTrackerView::OnMouseMove
- CPatternEditor::OnMouseMove
- CPatternEditor::ContinueMouseSelection
- CFamiTrackerView::BeginDragData
    - COleDataSource::DoDragDrop
    - ...
    - COleDropTarget::OnDrop
- CFamiTrackerView::OnDrop
- CPatternEditor::PerformDrop
- CMainFrame::AddAction
- CPatternAction::Redo
- CPatternEditor::DragPaste
- CPatternEditor::Paste(pClipData, PASTE_DRAG)
