

Project Proposal
(Topic: Non-T-pose)




CMPUT 414
Group E
Member Names:
Bicheng Yan (SID: 1372784)
Cheng Chen (SID: 1443652)
Yue Yin (SID: 1345121)
Xiaocong Zhou (SID: 1281462)











Introduction:

Today, 3D modeling is deeply developed and applied widely in different aspects such as video games, movie industry, creation of custom avatars for online shopping, and surgical sciences etc. To standardize the computation of 3D model, many 3D modeling software assume that a model, such as a 3D human, has to have a T-pose as the starting position. A T-pose implies a human is standing facing forward with the arms stretched out; therefore a T-pose model is the best choice for displaying different details and textures. However, this restriction is very hard to be achieved in motion captures in daily life. In addition, a significant amount of prepossessing is needed to adapt an arbitrary model to a T-pose. 

Figure 1: the T-pose allows for a better work on the folds. In some 	other poses like sitting pose, and running pose need more work on 	the fold because the mesh around the joints may be stretched or 	extended unnaturally.
Moreover, lot of problems appears in the translation between Non-T-poses to T-poses. The most obvious problem that happens in translation is that the motion in the translation animation will be quite unnatural, so that the model cannot be is used in other animations, and some of the details will be hidden. Another problem is that the  translations on models with strange poses will complicate calculation of the motion tracks in animations.

Figure 2: The two models come from a football video game, FIFA 2012. 	This is 	caused by the fault in resting the models to standard pose after some collisions.
Therefore, this project focuses on developing a simple method for natural transformation from Non-T-pose 3D models to T-pose models, so that 3D models with random poses can be standardized and used in other animations as quickly as possible. The project would be able to avoid the problems cause by the Non-T-pose model smoothly.


Implementation:

Our group will follow the following 6 steps to implement the translation from a Non-T-pose model to a T-pose model.


Step1: 
To find join points of a given skeleton in a BVH file. For this step we need to 		know how to load a BVH file and extract the data. Also, we need to understand 	the meaning of these data, so that we can set the data in a suitable data structure 	that can be accepted in the calculations in next steps.
Step2: 
Find the joint rotation values for the final T pose. This will be the last frame of 	the 	motion. This can be done by applying some mathematical functions.
Step3:
To calculate the final frame of the motion by interpolation methods. This step is 	important because the final frame will decide the track of motion in the 	translation animation.
Step4:
To develop an algorithm that can handle different initial Non-T-poses. This is the 	core of the project. We need some time to research, calculate, implement and 	refine the algorithm.
Step5: 
To implement the algorithm in java/C++.
Step 6:
Demo the translation animation in 3Dmax/Maya

What we have done:

Research for the topic
Group meetings
Planning for the project
Assigning jobs to each group member:
Bicheng --> coding and testing
Cheng Chen --> research for the topic and prepare for the demo
Yue Yin --> research for the topic and prepare for the demo
Xiaocong Zhou--> coding, planning, and reports and proposal

Time Line (Release Planning):

2015/02/10-19
Research and individual review on the topic
2015/02/20-27
The application should be able to load data from a bvh file
2015/02/28-2015/03/05
All group members have midterm exam, so no plan in that week
2015/03/06-12
The application should be able to analysis data from a bvh file, and output the 	data of skeleton final frame
2015/03/13-28
The application should be able to output data of track of the translation between 	 Non-T-pose models and T-pose models.
2015/03/29-2015/04/05
Complete the project report and demo

This time line is not the final version. Based on the progressing rate, and group members’ condition (sick, exam of other courses, problems in implementation etc.), the plan would be modified and updated immediately. After the individual project literature review, the group will understand the topic deeper, so after that the time line and the implementation step will become more specific and closer to the goal.





5. Reference:

N. Hasler, C. Stoll, B. Rosenhahn, and H. -p. Seidel. A Statistical Model of Human Pose and Body Shap. EUROGRAPHICS 2009 / P. Dutre and M.Stamminger, Volume 28 (2009), Number 2.

Edilson de Aguiar, Christian Theobalt, Sebastian Thrun, Hans-Peter Sedel. Automatic Conversion of Mesh Animations into Skeleton-based Animation. EUROGRAPHICS 2008 / G. Drettakis and R. Scopigno, Volume 27 (2008), Number 2.

Ilya Baran, Daniel Vlasic, Eitan Grinspun, Jovan Popovic. Semantic Deformation Transfer. ACM Transaction on Graphics,Vol. 28, No. 3, Article 36, Publication date: August 2009.

