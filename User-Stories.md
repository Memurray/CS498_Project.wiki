User Stories and Prioritization

**1:** (Completed Iteration 1) <br/>
**Title:** Tolerance adjust <br/>
**Priority:**  1 <br/>
**Units (Story Points):** 1 <br/>
The user is not satisfied with the automatic text replacement, so she uses a slider to adjust the tolerance so that the entirety of the letters are painted over. <br/>
**Tasks:**
* Add slider bar to UI.
* Refactor to allow configurable tolerance variable.

**2:** (Completed Iteration 2)  <br/>
**Title:**  Text delete<br/>
**Priority:**  1 <br/>
**Units (Story Points):** 13 <br/>
A user opens an image and uses the program to automatically remove the text from the image, preserving the background. <br/>
**Tasks:**
* Detect Edges.
* Segment Image by contiguous regions without edges.
* Flood fill regions to determine volume and categorize result.
* Interpolate over region to be removed to fill in background.


**3:**  (Completed Iteration 2) <br/>
**Title:**  Text replace<br/>
**Priority:**  2<br/>
**Units (Story Points):** 8 <br/>
The user opens an image and uses the program to automatically replace text in the image with their own text.
<br/>
**Tasks:**
* Input box for user text.
* Locate starting location of text.
* Determine height of removed region.
* Render text matching user text based on size data.

**4:** (Initial Implementation Completed For Final Presentation)<br/>
**Title:**  Text replace with font detection<br/>
**Priority:**  3 <br/>
**Units (Story Points):** 20 <br/>
The user opens an image and uses the program to automatically replace text in the image with their own text in the same font as the text in the original image.
<br/>
**Tasks:**
* Guess Font Size.
* Prompt user for what letter to match.
* Render proposed letter in varying fonts.
* Evaluate fitness function for measuring similarity.

**5:**  (Completed Iteration 1) <br/>
**Title:**  Bounding box <br/>
**Priority:**  1 <br/>
**Units (Story Points):** 2 <br/>
The user drags a box around the text she wants to remove/replace.
<br/>
**Tasks:**
* Mouse click and drag event tracking.
* Render rectangle based on click start and current mouse location.
* Refactor code to support subsection of array rendering (only in area selected).

**6:**  (Completed Iteration 3) <br/>
**Title:**  Font size adjust <br/>
**Priority:**  3 <br/>
**Units (Story Points):** 2 <br/>
The user wants to be able to adjust the size of the font manually.
<br/>
**Tasks:**
* Add a slider.
* Refactor code to allow for easily modifiable output.

**7:**  (Completed Iteration 2) <br/>
**Title:**  Save results <br/>
**Priority:**  2 <br/>
**Units (Story Points):** 2 <br/>
As a user of this program I would like to be able to easily save the result of the program to a new image file.
<br/>
**Tasks:**
* Add a save button to UI.
* Add event on button to save the image.

**8:**  (Completed Iteration 2) <br/>
**Title:**  Streamline UI <br/>
**Priority:**  3 <br/>
**Units (Story Points):** 2 <br/>
Some images can get very large so I want only the most critical options to take up screen space.
<br/>
**Tasks:**
* Move non-critical option to top bar, nested menus or auxiliary setting pop-up windows.
* Critical options condensed and streamlined.

**9:**  (Completed Iteration 2) <br/>
**Title:**  Replacement Option Selection <br/>
**Priority:**  2 <br/>
**Units (Story Points):** 3 <br/>
Some images perform better with different background replacement styles so while it's nice to have a good general solution I would like the ability to easily tweak the results to allow me to customize result. <br/>
**Tasks:**
* Add Settings window or file bar option buttons.
* Resolve order of operation restriction on vertical interpolation.

**10:**  (Completed Iteration 3) <br/>
**Title:**  Manual Font Type Selection <br/>
**Priority:**  3 <br/>
**Units (Story Points):** 5 <br/>
I would like to be able to have more options on what the new font looks like instead of just mimicking the original. <br/>
**Tasks:**
* Add UI elements to allow easy selection of font type and size.
* Refactor code to allow for easy swapping of this information (not just hardcoded).

**11:** (Completed Iteration 3) <br/>
**Title:**  More Save Options <br/>
**Priority:**  3 <br/>
**Units (Story Points):** 2 <br/>
I would like more control over how to save the file, not just .png <br/>
**Tasks:**
* Add more filetypes to drop down menu present in the file menu.
* Automatically adjust filetype append based on filetype selected.

**12:** (Completed Iteration 3) <br/>
**Title:**  Text Settings GUI <br/>
**Priority:**  2 <br/>
**Units (Story Points):** 5 <br/>
I would like all of the font and text setting all in one window together with the ability to preview the results. <br/>
**Tasks:**
* Create a GUI with all of the text settings appearing together.
* Refactor code so that changes in GUI will be dynamically updated in render panel.
