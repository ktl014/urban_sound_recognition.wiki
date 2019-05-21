Welcome to the urban_sound_recognition wiki!

Launch spawner through datahub.ucsd.edu
* Select option 3 with the GPU

Clone the Github Repo onto the server
* Click the `new` tab in the top right corner and select terminal
* Clone the repo. (fetch all the branches using `git fetch origin`
```
git clone https://github.com/ktl014/urban_sound_recognition.git
```

Copy dataset to the server
Below is an example of me copying my UrbanSound8K dataset to `urban_sound_recognition/dataset` on the remote server.
```
scp -r dataset/UrbanSound8K ktl014@dsmlp-login.ucsd.edu:urban_sound_recognition/dataset
```

Running a classification experiment

