# Pyrog validator documentation

The pyrog validator functionnality allows data experts to add comment and validate the attributes mapped by Arkhn.

1. Connect to [pyrog](https://pyrog.arkhn.com/login) with the given credentials on 

![](https://gitlab.com/arkhn/pyrog/-/wikis/uploads/0758cac2f9eca4973956f2bdffc6ca19/image.png)

2. Select the source to validate

![image](uploads/1a9a371f0529d5846ea44454766047ac/image.png)

3. Select the resource you want to validate (Mimic demo in the example)

First, click on the blue button (Select a resource), then select the resource you want to validate. On the left, you will see the name of the FHIR resource type, and on the right, its label.

![image](uploads/bea9d1031a7856ba14e51a529a400e41/image.png)

When a resource is selected, you will see the FHIR tree appearing on the left.

4. Select the FHIR attribute you want to validate by clicking on a terminal node

![image](uploads/4b0daf5a627cbc2dc73e145cd170b638/image.png)

You will see on the right part the mapping tool :
* At the top, the corresponding column from the source table or a static value.
* at the bottom, an array where you can visualise the source table


5. Commenting

You can add comments at the bottom of the page for each mapped attributes. Don't hesitate to comment if you have any doubt or if you validate this mapping

![image](uploads/705d33a41b789236bce268d6c58ca894/image.png)

------------

![image](uploads/8db4d29d1cbb5915c5f366bf6350a3ba/image.png)

6. Visualise the source table

To visualise the source table, you will have to select the right table corresponding for this resource. For example, for the FHIR Resource `Patient`, the corresponding table is `patients` in this example.

![image](uploads/8d044ef15263839fe18d5f0460d2cd55/image.png)

Pro tips :
To see which is the corresponding table, you can click on the three dots near the "Patient" blue button and see from which table comes the primary key

![image](uploads/c9ca076f4d96de16233237759d949303/image.png)

7. Show a preview of the FHIR resource

If you selected the right table, you will see flames :fire: at the begining of each line of the table.

![image](uploads/580105c39f8028075b8abc635bbadfde/image.png)

When you click on :fire:, the FHIR preview will appear.

![image](uploads/7b98cccd5e813cd1fdd6c76b29fb5d14/image.png)