# Welcome to the Donkey Car tutorial!

You can find more information about the DonkeyCar API [here](https://docs.donkeycar.com/utility/donkey/).

DonkeyCar uses a standard datastore named Tub. It contains the sensor data.  

The command to clean data in a Tub is:  
`donkey tubclean <folder containing tubs>`  

The command to train the driving model is:  
`donkey train --tub=<tub_path> --model=<model path> --type=linear`  
- tub_path is the path of the folder containing the tub datastore  
- model_path is the path where you will save your model  

The command to create a movie file from the images in a Tub is:  
`donkey makemovie --tub=<tub_path> --out=<tub_movie.mp4>`  
- tub_path is the path of the folder containing the images  
- out should contain the filename of the created movie  

The command to run the model is:  
`python manage.py drive --model <path to model>`

# Introduction to Pandas

10 minutes to pandas in this [10 min guide](https://pandas.pydata.org/pandas-docs/stable/user_guide/10min.html)
