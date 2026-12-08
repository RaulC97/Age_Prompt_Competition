# CAP6415 Computer Vision Competition - Generative Prompt Age Estimation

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

* ResNet 18 Frozen: 9.49 RMSE
* ResNet 18 Unfrozen: 8.73 RSME
* Deit Tiny Frozen: 7.64 RMSE

| Image | ResNet18 frozen | ResNet18 Unfrozen | Deit Tiny frozen | Diet Tiny Unfrozen |
| :--- | :--- | :--- | :--- | :---|
| <img width="100" height="100" alt="1ncbp1sz" src="https://github.com/user-attachments/assets/13a3861e-3310-40df-9b18-12a4ebecd9af" /> | 74.176 | 69.221 | 74.833 | 73.538 |
| <img width="100" height="100" alt="2vj3fiob" src="https://github.com/user-attachments/assets/1d1d1f0b-9a87-4753-9bf7-08607b7e80da" /> | 41.369 | 44.252 | 37.802 | 42.666 |
| <img width="100" height="100" alt="36l97l2t" src="https://github.com/user-attachments/assets/1b713c1c-f9bb-426b-88f2-4d0165e3239a" /> | 55.892 | 41.062 | 33.386 | 49.007 |
| <img width="100" height="100" alt="4biae6kf" src="https://github.com/user-attachments/assets/7d70bb07-2b0c-4a0d-af22-8953d36570fb" /> | 84.100 | 90.661 | 87.992 | 94.874 |
| <img width="100" height="100" alt="4ohr7yet" src="https://github.com/user-attachments/assets/d025c35d-950c-4465-b417-7825e9ac6c4c" /> | 89.278 | 82.609 | 78.952 | 88.673 |
| <img width="100" height="100" alt="4wp47t38" src="https://github.com/user-attachments/assets/200e21d2-d343-42ce-98d7-434decb24132" /> | 9.791 | 7.761 | 4.965 | 3.233 |
| <img width="100" height="100" alt="5b8fsiol" src="https://github.com/user-attachments/assets/4b2913e3-c7ab-49f7-af87-1311b0262a78" /> | 21.072 | 20.625 | 31.451 | 28.106 |
| <img width="100" height="100" alt="70zdlvrq" src="https://github.com/user-attachments/assets/8e026bb8-0afb-4850-83c7-ff3f02cdafd2" /> | 83.874 | 78.934 | 73.914 | 84.764 |
| <img width="100" height="100" alt="756vu5xn" src="https://github.com/user-attachments/assets/af27d957-564c-4885-bd1f-a5e1991ba221" /> | 58.516 | 61.035 | 57.104 | 53.018 |
| <img width="100" height="100" alt="994kcvs4" src="https://github.com/user-attachments/assets/1072364c-a0b1-4a65-b1e2-7768b4354df5" /> | 16.190 | 15.433 | 13.777 | 9.614 |


Looking at the images, all the models are struggling with the toddlers, teenagers and young adults. For more examples look at the up in the Evaluation section in the ipynb.

**For my final submission, I selected the Deit Tiny unfrozen model. I think it gives me the best result between younger age images and older age images. Please look at Raul_Chavez_submission_4.csv file**

## Future Improvements

Instead of using a pre trained model based on ImageNet we I could have used one that was trained on faces instead. I believe that was we saw that dip in the loss diagram above, because the model is still trying to match objects instead of ages.

Another improvement that could be made is to implement the weight random sample. If i figured out how to properly implement it, I believe the training would improve, improving the score. Thinking about it, I could have used  k fold validation as well.
