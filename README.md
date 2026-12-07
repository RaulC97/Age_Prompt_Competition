# CAP6415 Competition - Generative Prompt Age Estimation

**Raul Chavez - Z23688680**

**Professor Adzic**

**Last edit: 12-7-26**

## Overview

We are given 424 training images generated from GenAI model. Each were generated from a prompt asking to create a person at an age. In our training images, it ranges from 4 to 
104, with Age being the only other feature we have. Our goal is to create a model that can estimate the age. We can use any algorithm, per-trained model, for this competition. 
The competition is evaluated based on using RMSE on the estimated age and the real age used in the prompt.

## Configurations

I used Google Colab, with a pro subscription T4 GPU. If you are going to run the .ipynb file on your own setup, please update the path and directories. I used ResNet18 and Deit Tiny pretrained
models, so I have ImageNet preprocessing saved here. The number of epochs, random seed, and learning rate for frozen and unfrozen are also stored here.

## Exploratory Data Analysis

<img width="562" height="455" alt="Age_histogram" src="https://github.com/user-attachments/assets/3b98653d-2088-40bb-87af-8f728454d84d" />

Other than the image, the only feature were given is Age. The histogram seems pretty even, where only age ranges 24-34, 44-54, 74-84, and 94-104 have less images. Since this data is made 
up of people of different ages, I think its important really try catch the different age brackets, like toddler, teenager, young adult, adult, older adult and senior. For instance, there are a lot less
images of toddlers and teenagers than adults. If there arent enough toddler and teenagers in the training data, our model and predictions will suffer a lot here. I try different examples in the next section.

## Data Pipelining & Training and Evaluation

<img width="1089" height="584" alt="Augmented_images" src="https://github.com/user-attachments/assets/4d40aedc-d851-4df9-9a49-0bac24902b46" />

Again, im using ImageNet pre-trained models for transfer learning. In the image above, theses some data augmentations, of horizontal flip and a small blurring effect. I data to resize the images in order to 
better fit the model im using. Here I split the training and validation sets to 80 - 20. I mentioned before, I tried to capture the different age brackets so I tried using a weighted random sampler. I wasn't
entirely sure if i implemented corrected, because in my evaluation, the results for images seemed really off. So in the end, I didnt include this weighted random sampler. Still its commented in the code if you
wanted to try to re implement it.

Next is regular model training. Trained each model for 100 epochs, different learning rate if its the frozen or unfrozen model (will talk more about this in the next section), and and early stopping mechanism.
I used Adam optimizer and MSE loss for criterion. Throughout the training, the best weights are saved based on the validation RMSE. By default, if no improvements are made after 10 iterations, training is stopped early.

When the model is finished training, the fill test predictions in order to create and save the a csv for the kaggle competition.

## Models

As mention before, im using ResNet18 and Deit Tiny. For both, I have a frozen and unfrozen models. Frozen models only have the fully connected layers changed, while the weights in the other layers are frozen. Unfrozen models have the same changes of
frozen model, but the layer before the fully connected weights are not frozen. To avoid posting all the diagrams of each model, I'll just describe the ResNet 18 unfrozen model. 

<img width="1088" height="396" alt="ResNet-18 unfrozen transfer learning diagram" src="https://github.com/user-attachments/assets/9f328039-cc4d-4c52-9962-823c1d9963fc" />

All the models had this effect where they each dipped very low after a few epochs. After that dip, the validation RMSE ranges from 8.40-6.60. After each training, I build the model again, loading in the best weights and create the csv submission file, and print out the head
of just so i can compare with the actual image.

## Evaluation

As of 12-7-26, I have entered 3 different submissions. One was frozen ResNet18 model with a score of 9.49. Next was unfrozen ResNet18 model with a score of 8.73, and finally the the Deit Tiny frozen model with 7.64. All these scores were made before the full testing images were released. Small improvements, but still on the lower end of the competition.

| Image | ResNet18 frozen | ResNet18 Unfrozen | Deit Tiny frozen | Diet Tiny Unfrozen |
| --- | --- | --- | --- | ---|
| 1ncbp1sz.jpg | 74.176 | 69.221 | 
