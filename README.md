
---File Structure---

- 'report.pdf' is the report of the homework.

image_stitching:
- 'results' folder that contains the stitched results for given homework data. Each image file is named according to the original images' index name.
- 'image_stitching.ipynb' file contains the all of the pipeline for stitching given two images. Second cell of the file takes the paths of the two input images. Output will be displayed in the cell output of the last cell. Intermediate results and figures are also printed.


disparity_estimation:
- 'results' folder that contains the result screenshots that contains numerical and visual results for the given cloth and plastic images.
- 'estimate_disparity_map.ipynb' file contains the all of the pipeline for estimating disparity map. Note that file paths inside of the code should be fixed for the new environment. Output is shown in the last cell's output. If output path is also fixed, it saves the output.



---Required Libraries---
Code is written in python and the listed libraries are used to run the code.
- opencv
- scipy
- matplotlib
- numpy
- jupyter

For more details, you can read our [project report](./Report.pdf).