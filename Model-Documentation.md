# Model Documentation

# Adding a model
1. Folders
   - If there isn't a folder for your model in the ```models``` folder detailed below, create one and give it the name of the model
2. Populate Folder
   - In your model folder, add the following necessary files as per the spec below: ```model.h5```, ```labels.txt```, ```preprocess.py```

The model should be automatically picked up.<br>
You can check by checking if the model name is in the results from the endpoint ```/api//available_models```.

## Expected Folder Structure
Each model is expected to have one folder under the ```backend\library\models``` directory.<br>
Each model folder must have ```model.h5```, ```labels.txt```, ```preprocess.py```

E.g.
```bash
└── backend
    └── library
        └── models
            ├── EXAMPLE_MODEL_NAME
            |   ├── model.h5
            |   ├── labels.txt
            |   └── preprocess.py
            └── ANOTHER_EXAMPLE_MODEL_NAME
                ├── model.h5
                ├── labels.txt
                └── preprocess.py
```
# ```labels.txt```
The ```labels.txt``` file is utilised to label predictions from the model correctly.<br>
The program expects ```Labels.txt``` to contain one label per line, with the total amount of lines equal to the labels for the ```model.h5```<br>
e.g.
```
label1
label2
label3
```
# ```preprocess.py```
```preprocess.py``` is used to preprocess the images sent to the model.<br>
## Expectations
- ```preprocess.py``` is expected to have a function: ```img_preprocess(img_path)```
- ```img_preprocess(img_path)``` should
  - import the image from img_path
  - manipulate the image as necessary (optional)
  - and finally return a image object which can be passed into keras' ```load_model().predict(img)``` as the ```img``` variabl
