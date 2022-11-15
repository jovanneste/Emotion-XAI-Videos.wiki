09/11/2022

## What has been achieved so far?

- Manually annotated 100 of these videos as exciting (or not) and funny (or not) 
- Used model on annotated data
- Implemented uncertainty sampling

## Topics for meeting

- Should I implement entropy uncertainty sampling (US)
- How do I know if US has worked (is +3% SS?)?
- Density sampling 

## Meeting Summary 

- Think about explainability of model 
- Look into the misclassifications 
- How different are the adverts the basic model was trained on to the old adverts we are using the model on 
- Use cross validation on the annotated videos 
- Whisper API
- Compare uncertainty sampling to random sampling 
- Look in the fairness and biases on the model

## Things to do 

- Train on 100 videos using cross-val (5 fold)
- Crawled video length distribution graph
- Look into explanation in video classification
- Use whisper for ASR on videos
- Figure out the mismatch from csv to videos [500 entries in csv but 4K downloaded]
- Gender and popularity bias in video ads
- Implement random sampling to use as baseline 
- Create file for all results
