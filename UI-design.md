## Text layout

The Flutter `Text` widgets are not sufficient for the text layout requirements of a Bible app. 

<img width="374" alt="Screenshot 2024-12-26 at 12 59 21" src="https://github.com/user-attachments/assets/56eb3d6e-6fd7-4212-bc3d-d43afec62dda" />
<img width="369" alt="Screenshot 2024-12-26 at 13 12 28" src="https://github.com/user-attachments/assets/807dc669-52ed-4566-aaa6-006e1685d4be" />

The superscript verse numbers and footnote letters could be done with a [transform](https://medium.com/@anna_muzykina/superscript-and-subscript-text-in-flutter-2d4f76ef18d3), but there is no apparent solution for the paragraph spacing and indentation with appropriate line-wrapping.

Another requirement will be highlighting/selecting without including non-scripture header titles.

One potential solution is to develop a custom text painting widget:

- It will take in a list of USFM markers and text, which it will use to format and layout the text in the given size constraints.
- This will require making each word a `Paragraph` object and then measuring and laying out each line.
- The widget should also handle gestures for tap, double tap, pinch to zoom, returning the tapped verse, etc.
- It should allow highlighting and return the location and verses of the highlight needed for building a context menu.

## Tabbed navigation

The open verses will display like browser tabs across the app bar. 

<img width="582" alt="Screenshot 2024-12-26 at 13 41 46" src="https://github.com/user-attachments/assets/3b1c1544-053b-473a-b04f-eadec438ddc0" />

- The open tab will be highlighted and have an x to close it. 
- The tabs can also be dragged to reorder.
- A new tab will show the book/chapter selector.
- When a chapter has been selected, the tab will show the text for that chapter.
- Single tapping the text will hide the app bar and enter full screen mode.