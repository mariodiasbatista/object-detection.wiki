For all the presented scenarios the training is done using the same process and repeating the training until we achieve the optimal results, lets check what needs to be done to obtain optimal training:

1. Create a dataset, we can use a already created dataset as on Scenario 1 or create our own dataset as on Scenario 2
2. Define a pattern to be detected on this case lets try to **Detect Rotten Apples** so we need to get around 600 pictures of different rotten apples 
3. Create the **configs_model.yaml** important to have the dataset settings.
4. If we are creating the dataset from scratch we need to label the images with one class **rotten apple** 
5. Get 10 pictures of **rotten apples** not used on training and 10 pictures of **fresh apples**, lets save that to understand we if achieve optimal results.

![Flow](https://raw.githubusercontent.com/mariodiasbatista/object-detection/refs/heads/main/scenarios/flow2.gif)

# Scenario 1

### Train with annotated Images from [Open Images Dataset](https://storage.googleapis.com/openimages/web/visualizer/index.html) (fine tunning)

# Scenario 2

### Train with custom annotated Images from the user (training form scratch)

# Scenario 3

### Inference, put the trained model detecting on image

# Scenario 4

### Inference, put the trained model detecting on video

# Scenario 5

### Check all Results