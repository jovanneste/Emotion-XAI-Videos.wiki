16/11/2022

## What has been done

- Re ran model with LSTM (better results)
- Trained on 100 videos using cross-val (1 fold)
- Crawled video length distribution graph
- Look into explanation in video classification
- No idea why there was a mismatch from csv to videos 
- Implemented random sampling to use as baseline 
- Created file for all results

## Topics for meeting

- Better results on test than train ??
- I think I need more annotated data, since model does not improve with random sampling
- Find a cut-off for video length 
- Explainability or AL?

## Meeting Summary 

- Went through results 
- Decided on a 50 second cut-off for videos 
- Possibility of exploring video to text 
- Retrieval task to find images that explain why a video is funny/exciting 
- Explanation methods for images (SHAP v LIME)
- Generate synthetic videos for annotation

## Things to do 

- Read articles on image explainability methods 
- Come up with a plan 
- Decide if we ditch AL
