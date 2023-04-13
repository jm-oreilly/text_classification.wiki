# Failure Classification Model

The aim of this is to create a model that learns the association between certain words that the crew or incident reference and the failure classification. It utilises a dataset that contains historical consolidated failures. Given a new defect, we use the model to assign it a failure (Partial, Assisted, Unassisted, No Failure). The classifier makes the assumption that each new incident is assigned to one and only one failure category. A simple chart of the mechanisms involved is as follows:

![Untitled](https://user-images.githubusercontent.com/119287550/231685817-f88b5a7c-99a8-4da9-a2a4-52b99e4fc642.png)

