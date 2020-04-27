# Pyrog validator documentation

The pyrog validator functionnality allows data experts to add comment and validate the attributes mapped by Arkhn.

1. Connect to [pyrog](https://pyrog.arkhn.com/login) with the given credentials on 

![image](https://user-images.githubusercontent.com/48218773/80394841-b7f40400-88b2-11ea-806e-598dc6490731.png)

2. Select the source to validate

![image](https://user-images.githubusercontent.com/48218773/80395039-fab5dc00-88b2-11ea-9a40-0fd1f8c16bef.png)

3. Select the resource you want to validate (Mimic demo in the example)

First, click on the blue button (Select a resource), then select the resource you want to validate. On the left, you will see the name of the FHIR resource type, and on the right, its label.

![image 2](https://user-images.githubusercontent.com/48218773/80395097-0a352500-88b3-11ea-973d-dbed436af0f8.png)

When a resource is selected, you will see the FHIR tree appearing on the left.

4. Select the FHIR attribute you want to validate by clicking on a terminal node

![image 3](https://user-images.githubusercontent.com/48218773/80395125-10c39c80-88b3-11ea-997c-c2ddb61ad98a.png)

You will see on the right part the mapping tool :
* At the top, the corresponding column from the source table or a static value.
* at the bottom, an array where you can visualise the source table

5. Commenting

You can add comments at the bottom of the page for each mapped attributes. Don't hesitate to comment if you have any doubt or if you validate this mapping. You can also click on the green tick to validate the attribute.

![image](https://user-images.githubusercontent.com/48218773/80396516-0acebb00-88b5-11ea-8eef-1400f2080d18.png)
------------
![image 5](https://user-images.githubusercontent.com/48218773/80395200-2769f380-88b3-11ea-9800-46cfc2497451.png)

6. Visualise the source table

To visualise the source table, you will have to select the right table corresponding for this resource. For example, for the FHIR Resource `Patient`, the corresponding table is `patients` in this example.

![image 4](https://user-images.githubusercontent.com/48218773/80395167-1b7e3180-88b3-11ea-9c1c-76729aae25b6.png)

Pro tips : to see which is the corresponding table, you can click on the three dots near the "Patient" blue button and see from which table comes the primary key

![image 6](https://user-images.githubusercontent.com/48218773/80395237-33ee4c00-88b3-11ea-8368-062e73a7d7ab.png)

7. Show a preview of the FHIR resource

If you selected the right table, you will see flames :fire: at the begining of each line of the table.

![image 7](https://user-images.githubusercontent.com/48218773/80395261-3badf080-88b3-11ea-9919-98c9178cc921.png)

When you click on :fire:, the FHIR preview will appear.

![image 8](https://user-images.githubusercontent.com/48218773/80395275-4072a480-88b3-11ea-8a64-d609e1460257.png)
