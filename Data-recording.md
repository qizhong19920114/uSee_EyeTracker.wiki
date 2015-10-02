## 6 types of output: 
* Eye data [x,y,time], x and y are gaze point in the scene camera views
* Scene video (with gaze point marked) and eye video (with pupil marked)
* Picture in picture with Scene video and eye video in the corner
* Audio recording
* Socket out data (when using server mode)
* PC events ( mouse click, keyboard strokes, active window name)

## Calibration
* Map the eye gaze point to the scene view 
* Use 9-dot calibration or 5-marker calibration to obtain mapping model
* Use area of interest selection to speed up the calculation

## Validation
* Redo the 9-dot or 5-marker process
* Compare the predicted gaze point with the actual dots position 
* If the error is bigger than a given number, notify user to redo the calibration 

## Steps for initialization 
* Notify user to adjust eye camera focus to get a clear view in eye view display
* Notify user to select the area of interest in eye view display
* Use 9-dot or 5-marker to calibrate
* Validation

## Setting should include: 
* Resolution
* Recording mode (full mode or background mode)
* IP/Port for socket server/client
* Data to save (choose from 6 types of output)
* Setting should be saved in a .xml or .cfg file

## Miscellaneous 
* User can choose to open an exiting project with a preconfigured setting 
* User can start a new project which will create a .proj file
* On starting up, User will be asked to choose a saving directory, then given instructions of how to calibrate
* After calibration and validation, user should see a button for start and stop operation 
* There should be short cuts for start and stop recording operation
* Upon finishing recording, the window should pop up showing the folder where the data is saved