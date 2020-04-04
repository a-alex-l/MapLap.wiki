# MapLap project.

## What does it do ?
MapLap Project is a converter image of geometric patter in files such as photographs, scans or screenshot to LaTeX file of pdf.

## How do you use it ?
1. Start the application.
2. Open file in suitable format like _YourFileName.jpeg_ or _YourFileName.png_ and so on.
3. Select the area for detecting your figures.
4. Find your own optimal parameters for detecting or use integrated autocomplete.
5. Select the save format like _YourFileName.tex_ or _YourFileName.pdf_

## How does it work ?
* For Interface we use **tkinter** library.
* For Detector we use **OpenCV** library. Mostly it is Hough Transform for lines and circles.
* For LaTeX operations we use **PyLaTeX** library.