On the present scenarios the training is done using the same base process and repeating the training until we achieve the best output, lets check the flow for what needs to be done to obtain optimal results:

![Flow](https://raw.githubusercontent.com/mariodiasbatista/object-detection/refs/heads/main/scenarios/flow.gif)

1. Create a Dataset, we can use an already created dataset as on Scenario 1 or create our own dataset as on Scenario 2
2. Define a Pattern to be detected on this case lets try to **Detect Rotten Apples** so we need to get around 600 pictures of different rotten apples 
3. Create the Dataset **configs_model.yaml** important to have the dataset settings.
   If we are creating the dataset from scratch we need to label the images with one class **rotten apple** 
4. Begin the Training, configure between 10 to 20 epochs.
5. Save the Training, the default path is always runs/detect/train**[n]**/weights/last.pt
   *  **[n]** is for the number of train repetitions being the last better then the previous
   *  last.pt is the Model file result of the training 
6. Evaluate the Model, with mode=val, it will return a set of graphics and metrics to check confidence level of the detection
   * best.pt is the Model file with best optimal results to be evaluated 
7. Define Confidence, if the model after a series of trainings its not satisfying you can define a confidence on the prediction (conf=0.5), by this all patterns with confidence less then 0.5 will not be detected.
8. Test the Model, get 10 pictures of **rotten apples** not used on training and 10 pictures of **fresh apples**, this will  help to understand we if achieve optimal results by predicting on the detection with diferentent sources.
If not satisfied repeat the Training flow.
9. If the Model is detecting with confidence is ready for **Inference**.

---

# ✅Scenario 1

### Train with annotated Images from [Open Images Dataset](https://storage.googleapis.com/openimages/web/visualizer/index.html) (fine tunning)

---

# ✅Scenario 2

### Train with custom annotated Images from the user (training from scratch)

In this scenario downloaded 600 pictures from a source with rotten apples pictures

(https://www.kaggle.com/datasets/muhriddinmuxiddinov/fruits-and-vegetables-dataset).

As this data was not labelled with class **Rotten Apple** the labelling was done using a online labelling tool https://www.makesense.ai/ for 600 images.

Also a set of 10 images of Rotten Apples not used to label for the training and 10 Images of Fresh Apples where saved to test to check the model results.  

The remaining process is relative to the training itself using  Google Colab to execute yolo trainning.

<a href="https://colab.research.google.com/github/mariodiasbatista/object-detection/blob/main/scenarios/scenario2.ipynb" target="_blank">
<img data-canonical-src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab" src="https://camo.githubusercontent.com/96889048f8a9014fdeba2a891f97150c6aac6e723f5190236b10215a97ed41f3/68747470733a2f2f636f6c61622e72657365617263682e676f6f676c652e636f6d2f6173736574732f636f6c61622d62616467652e737667">
</a>

Results:

The desirable results were achieved using 3 training repetitions and defining confidence level higher then 0.5

---

# ✅Scenario 3

### Inference, put the trained model detecting on image

---

# ✅Scenario 4

### Inference, put the trained model detecting on video

---

# ✅Scenario 5

### Check all Results