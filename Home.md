
## **_Overview of the boundary condition framework_**

[![Everything Is AWESOME](https://user-images.githubusercontent.com/46830884/155431788-fe6770de-4c38-4ab4-943c-efe8892a8a77.JPG)](https://youtu.be/-2RJyAPvY6E)





## _The main class of the "boundary condition" i.e **MainBC**_

[![Everything Is AWESOME](https://user-images.githubusercontent.com/46830884/155432548-3e2f9792-0b60-4e77-8381-1a84583d60fc.JPG)](https://youtu.be/N19IXY2CIdE)







## _The main algorithm of the boundary condition framework_

[![Everything Is AWESOME](https://user-images.githubusercontent.com/46830884/155432192-c6aca56a-27a1-4240-aa87-382842aed181.JPG)](https://youtu.be/gU1zMWC9kjM)





## _How to develop a new boundary condition, using the framework?_

[![Everything Is AWESOME](https://user-images.githubusercontent.com/46830884/155432293-41f48ad0-542b-4977-a2ff-46ffec26eb6a.JPG)](https://youtu.be/Gdvo3ZMlQl8)




## _The data structure of the framwork_
<a 
href="https://youtu.be/BZM1i2QuDO8" 
target="_blank"><img src="https://user-images.githubusercontent.com/46830884/155458598-a98fa90b-cae4-4d83-9750-00022383d48b.PNG" 
alt="IMAGE ALT TEXT HERE" 
width="940" 
height="380" 
border="20" 
/></a>



## _How to use the boundary condition framework in an LBM code_

The application of this framework is to use it in any desired LBM code. In addition to the provided video, the below steps should be done:
### 1. Implement the _**DataStBC**_ class:
To develop a new data structure for the boundary condition framework it is required to implement the _**DataStBC**_ class. Let's call this class _**DataStructure**_. To do that, all the virtual functions should be implemented.


### 2. Create an object from the _**DataStructure**_ class. 
Let's call this object _**dataSt**_.


### 3. Create an object from the _**MainBC**_ class:
First of all, let's create an object from the _**MainBC**_ class and call it _**mainBC**_. To create this object it is needed to pass the _**dataSt**_ object as an argument of the constructor of the _**MainBC**_ class. In this way, the BC framework and LBM code are linked. 


### 4. Calculate unknown boundary PDFs:
Now, in the LBM code at some points, it is required to calculate unknown PDFs. In order to perform that the main function of the boundary condition framework, i.e. _bcPDFvCalculation()_, is invoked. 


<a 
href="https://youtu.be/5VI2_n2tpB0" 
target="_blank"><img src="https://user-images.githubusercontent.com/46830884/155458900-43312cbe-f4ca-4b37-a700-7b4df207725c.PNG" 
alt="IMAGE ALT TEXT HERE" 
width="940" 
height="380" 
border="20" 
/></a>



