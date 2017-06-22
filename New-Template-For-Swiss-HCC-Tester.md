The Swiss HCC tester uses templates to identify reference points on probe needles and on the chips. The stage is then moved to make sure that the two reference points align.

A template consists of a an image that should be matched to the camera feed and the position of the reference point in the image. A set of this is needed for both the chip and the probe needles. This tutorial demonstrates how to create such a template.

## Making the probes template image
1. Install the probe card in the probe station at the desired location.
2. Start chister and manually move the platform where the background is uniform.
3. Save a picture of the camera feed as _probes\_xxx.png_. It should look as follows:
![probes image](http://i.imgur.com/5mvYn46.png)
4. Repeat step 3 for different positions of the stage. This is useful for cancelling out noise in the background stage.
5. Open the **FindProbesAvg** Jupyter notebook and edit the first entry to point to the image files you took earlier. The _xxx_ should be replaced by a wildcard *.
6. Run the notebook and examine the output. Field 3 should show the averaged image.

![averaged probes image](http://i.imgur.com/3koruPl.png)

Field 4 shows the histogram of intensities in the image. A clear separation should be seen between the probe cards (black, low intensity) and the background (bright, high intensity). Pick an intensity cut that clearly separates the two.

![http://i.imgur.com/UzxpXqC.png](probes intensity)

Field 5 shows the result of applying the intensity cut (edit *thecut* in field1 and rerun if default does not work).

![probes outline](http://i.imgur.com/tT9nYjP.png)

7. Download the image (saved as _probestemplate.png_ in field 5) to disk and crop out a small area that will form the template. The final HCC probes image is the following.

![probes template image](http://i.imgur.com/2cLVcLi.png)

## Making the chip template image
1. Load the chip into the probe station.
2. Start chister and manually move the platform until the chip corner is in the center of the view and not obscured by the probe needles.
3. Rotate the stage until the chip is aligned with the camera edge.
4. Save a picture of the camera feed as _chip.png_. It should look as follows:

![chip image](http://i.imgur.com/0oKToS1.png)

5. Crop out a corner of the chip that will form the template. The final HCC probes image is the following.

![chip template image](http://i.imgur.com/Xs1TJCy.png)

## Adding the template
1. Open _Preferences_ from the chister toolbar.
2. Open the _Swiss HCC_ page.
3. In the _Chip Template_ area, click "New" and give the template a new name.

![swiss hcc settings page](http://i.imgur.com/G8dYwcT.png)

4. Double click the "Probes Template" text and select the probes image prepared earlier.
5. Double click the "Chip Template" text and select the chips image prepared earlier.
6. Single click on each image to select reference points (one per image). A red point will appear for each reference point. The reference points will be aligned by chister. The final product will look similar to the following.

![swiss hcc new template](http://i.imgur.com/Z6dHlWZ.png)

7. Click _Save_ to save the template. The _Save_ button must be used for any changes to become valid.