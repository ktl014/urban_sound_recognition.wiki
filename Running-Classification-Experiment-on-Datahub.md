# Welcome to the urban_sound_recognition wiki!

Launch spawner through datahub.ucsd.edu
* Select option 3 with the GPU

Clone the Github Repo onto the server
* Click the `new` tab in the top right corner and select terminal
* Clone the repo. (fetch all the branches using `git fetch origin`
```
git clone https://github.com/ktl014/urban_sound_recognition.git
```

# Virtual Env Set Up
```
pip install --user librosa
```

Copy dataset to the server
Below is an example of me copying my UrbanSound8K dataset to `urban_sound_recognition/dataset` on the remote server.
```
scp -r dataset/UrbanSound8K ktl014@dsmlp-login.ucsd.edu:urban_sound_recognition/dataset
```

# Preprocessing dataset
Given the large scale preprocessing, we prepare the dataset in a separate step before training and testing.
Below is an example of using `prepare_db.py` to prepare a dataset on Fold 4.
- **--fold**: Fold to prepare dataset(default: 1)
- **--quick_dev**: Flag to extract 200 randomized audio files for quick development (default: False)
- **--debug**: Flag to test a generated dataset by viewing dataloader outputs(default:False)
- **--save**: Flag to not save a dataset(default:True)
```
python prepare_db.py --fold 4
```
This will save a `fold4_features.npy` and `fold4_labels.npy` to your `urban_sound_recognition/data/folds`.
Right now the script is only capable of saving 1 fold for each dataset and can't combine them.

## Test the dataloader with newly generated dataset
To test it I would run:
```
python prepare_db.py --fold 4 --debug
```
This will print out the max, min, shape of each item of the dataloader (e.g. image, label).
Look at `UrbanSoundDataset.__getitem__` for more detail.

# Running a classification experiment
Run `python training_lstm.py` to train and test the classifier. Below is a breakdown of the arguments:
- **-e**, **--epochs**: epochs (default: 20)
- **--train_fold**: Training Fold (default: 0)
- **--test_fold**: Testing Fold (default: 0)
- **--useGPU_f**: Flag to use GPU (STORE_FALSE)(default: True)
- **--batchSize**: batch size (default: 1)
- **--net**: network architecture(default:VGG)
- **--model**: model type(default:CNN)

## CNN
```
python training_lstm.py -e 1 --train_fold 1 --test_fold 3 --useGPU_f --batchSize 1 --model CNN
```

## CRNN
```
python training_lstm.py -e 1 --train_fold 1 --test_fold 3 --useGPU_f --batchSize 1 --model CRNN
```
