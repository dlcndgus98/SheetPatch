# SheetPatch beta quick start

Extract the ZIP and open index.html in a recent version of Chrome or Edge. No installation or internet connection is needed. Select English in the top-right menu to switch from Korean.

## Try the 3×3 flower demo

1. **Inspect the original.** Click **Open 3×3 demo**. The original is on the left, the edited sheet in the middle and the merged result on the right. The result starts as a copy of the original.
2. **Highlight changes.** Enable **Changed cells** and **Changed pixels**. Orange outlines mark changed cells. Pink marks pixels with different RGBA values. Turn both off again to compare the flower colors.
3. **Approve a polygon.** Choose **Polygon lasso**. On the edited sheet, click at least three points around the center flower. Click **Approve area**. Check that only the selected part changed on the right. Backspace removes the last point. Esc clears an unfinished selection.
4. **Save the PNG.** Click **Save PNG**. After verifying the pixels, the browser starts downloading flowers-patched.png. Selection lines and highlights stay out of the file.

## Use your own images

Open two still PNG or WebP images with matching pixel dimensions. Enter the actual column and row counts for each sheet. 16-bit PNGs are unsupported. Save your work before changing either file or grid, as these changes clear all approvals.

Approved areas take the edited pixels, including transparency. Overlaps count once. Delete an area from the list or use **Undo** to reverse the last approval or deletion.

## Privacy

SheetPatch reads, compares, merges and verifies images locally in your browser. It does not upload files to a server. Your browser's download settings determine where the PNG is saved.
