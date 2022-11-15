19/10/2022

## What has been achieved so far?

- Research into neural networks and previous work done on CNNs
- Crawled internet archive site and downloaded almost 5000 (<30 MBs) video adverts 
- Defined what funny and exciting advertising videos were
- Manually annotated 100 of these videos as exciting (or not) and funny (or not) 

## Topics for meeting

- Normalise videos 
- Research into TensorFlow 
- CNN for image classification then use it for video classifier using rolling average (average of last k frames - how do I choose k)
  - Naive way (frame by frame) bad - prediction flickering, resource hunger and time consuming 
- What makes this weak supervision 
- Bootstrapping mentioned in description 
- Is this going to work 

## Meeting Summary 

- We are going to train on small data and test on big 
- Active learning; look at which points are the most uncertain from the sigmoid function and sort 
- Annotate the points with worst probabilities 
- We will build a model with 50 of the 100 annotated videos using the masters model build last year 
- Active learning paper introduced (we have multi class classification problem which is different from the paper)
- Use fixed length interval sampling for key frames 

## Things to do 

- New paper on active learning to read
- Look at and run source code from masters project (play with parameters)
- Report on what I learning from paper and what parts of the project I could reproduce myself with the code

