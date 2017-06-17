I finished the main part of initialization work in this paper.

The next main step is to implement:
1. Layer decomposition-solving Eq.10 using IRLS and 
2. Motion fields updating -solving Eq.14 using IRLS

Remaining work needs to be done is  
~~1. To fix the Matrix data type in initial decomposition~~     
~~2. To fix image warping in the case of "outlier" correspondence in the borders~~      
3. To switch image warping from direct alignments to iterative warpings


Current differences between the original paper and the implemented work are:     
1. edgeflow part: deepflow with edge filters instead of MRF framework      
2. visual surface interpolation, currently using epicflow interpolation      

After discussing with the author of the original paper, one parameter can be considered: 
1. A parameter to choose larger motion fields as foreground or background motion layers
