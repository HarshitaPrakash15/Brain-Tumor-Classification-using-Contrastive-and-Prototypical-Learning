 Traditional supervised learning faces difficulties because labeled data is fre
quently sparse. A hybrid framework is suggested as a solution to issues like
 overfitting and annotation costs. A ResNet-50 encoder that has been pre-trained
 on MRI images is self-supervised by the SimCLR framework, enabling it to cre
ate reliable features without labels. A prototypical network, ProtoNet, is used
 for few shot learning after the pre-trained encoder has been refined on a small
 labeled dataset. With just a few labeled samples per class, the ProtoNet few shot
 classifier produces an accuracy of 91%, while the optimized supervised model
 attains an accuracy of 99.88%
